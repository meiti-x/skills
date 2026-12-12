# Kotlin / Android Code Review Guide

> Kotlin/Android code review guide covering coroutine scopes and cancellation, Flow pitfalls, Compose recomposition, null safety, memory leaks, architecture layering, and sealed-class state modeling.

## Table of Contents

- [Coroutines: Scopes and Cancellation](#coroutines-scopes-and-cancellation)
- [Flow Pitfalls](#flow-pitfalls)
- [Jetpack Compose Recomposition](#jetpack-compose-recomposition)
- [Null Safety Patterns](#null-safety-patterns)
- [Memory Leaks](#memory-leaks)
- [Architecture: ViewModel and Repository](#architecture-viewmodel-and-repository)
- [Sealed Classes and State Management](#sealed-classes-and-state-management)
- [Review Checklist](#review-checklist)

---

## Coroutines: Scopes and Cancellation

> 📖 For general concurrency patterns and cross-language examples, see [Async & Concurrency Cross-Language Guide](cross-cutting/async-concurrency-patterns.md)

### Avoid GlobalScope

```kotlin
// ❌ GlobalScope lifetime is uncontrolled; coroutine keeps running after Activity/Fragment is destroyed
GlobalScope.launch {
    val data = api.fetchData()
    binding.textView.text = data.title // Crash: view destroyed
}

// ✅ use viewModelScope; cancelled automatically when the ViewModel is cleared
class MyViewModel(private val repo: Repository) : ViewModel() {
    fun loadData() {
        viewModelScope.launch {
            val data = repo.fetchData()
            _uiState.value = UiState.Success(data)
        }
    }
}

// ✅ in Activity/Fragment use lifecycleScope
class MyActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            val data = repo.fetchData()
            binding.textView.text = data.title
        }
    }
}
```

### Do Not Swallow CancellationException

```kotlin
// ❌ catching all exceptions loses the cancellation signal
viewModelScope.launch {
    try {
        repo.fetchData()
    } catch (e: Exception) {
        // CancellationException is swallowed; coroutine cannot cancel
        showError(e)
    }
}

// ✅ rethrow CancellationException
viewModelScope.launch {
    try {
        repo.fetchData()
    } catch (e: CancellationException) {
        throw e // Must rethrow
    } catch (e: Exception) {
        showError(e)
    }
}

// ✅ or use catch with ensureActive
viewModelScope.launch {
    try {
        repo.fetchData()
    } catch (e: Exception) {
        ensureActive() // Rethrows if cancelled
        showError(e)
    }
}
```

### CPU-Bound Work Must Check Cancellation

```kotlin
// ❌ CPU-heavy work ignores cancellation and runs to completion even after cancel
viewModelScope.launch(Dispatchers.Default) {
    for (item in largeList) {
        heavyComputation(item)
    }
}

// ✅ periodically check isActive or call ensureActive
viewModelScope.launch(Dispatchers.Default) {
    for (item in largeList) {
        ensureActive() // Throws CancellationException if cancelled
        heavyComputation(item)
    }
}

// ✅ or use yield to give up the thread
viewModelScope.launch(Dispatchers.Default) {
    for (item in largeList) {
        yield() // Checks cancellation + yields to other coroutines
        heavyComputation(item)
    }
}
```

### Wrap Blocking Calls with runInterruptible

```kotlin
// ❌ calling blocking I/O directly in a coroutine blocks a thread-pool thread
viewModelScope.launch(Dispatchers.IO) {
    val result = blockingLibraryCall() // Blocks IO thread
}

// ✅ wrap blocking calls with runInterruptible so cancellation can interrupt
viewModelScope.launch(Dispatchers.IO) {
    val result = runInterruptible {
        blockingLibraryCall() // Interrupted on cancellation
    }
}
```

### Choose the Right Dispatcher

```kotlin
// ❌ CPU-bound work on the IO dispatcher (pool is too large; wastes resources)
viewModelScope.launch(Dispatchers.IO) {
    val bitmap = decodeImage(byteArray) // CPU-bound on IO pool
}

// ✅ CPU-bound on Default; I/O on IO
viewModelScope.launch(Dispatchers.Default) {
    val bitmap = decodeImage(byteArray) // CPU-bound on Default pool
}

// ❌ I/O on the Default dispatcher (pool is too small; easy to starve)
viewModelScope.launch(Dispatchers.Default) {
    val response = okHttpClient.newCall(request).execute() // I/O on Default pool
}

// ✅ I/O on the IO dispatcher
viewModelScope.launch(Dispatchers.IO) {
    val response = okHttpClient.newCall(request).execute()
}
```

### launch vs async

```kotlin
// ❌ using async only to "fire and forget" when no return value is needed
viewModelScope.launch {
    async { analytics.trackEvent("click") } // Overkill
}

// ✅ use launch when you do not need a return value
viewModelScope.launch {
    launch { analytics.trackEvent("click") }
}

// ✅ use async when you need return values and may run in parallel
viewModelScope.launch {
    val deferredA = async { api.fetchA() }
    val deferredB = async { api.fetchB() }
    val result = combine(deferredA.await(), deferredB.await())
}
```

### Do Not Break Parent-Child Relationships with Job()

```kotlin
// ❌ Job() cuts off cancellation propagation from the parent
viewModelScope.launch {
    launch(Job()) { // Detached from parent scope!
        importantWork() // Will NOT be cancelled when viewModelScope cancels
    }
}

// ✅ keep the default parent-child relationship
viewModelScope.launch {
    launch { // Child of viewModelScope
        importantWork() // Cancelled when viewModelScope cancels
    }
}

// ✅ if you truly need an independent lifetime, manage it explicitly and document why
class MyManager(private val scope: CoroutineScope) {
    // Independent lifecycle managed by MyManager.shutdown()
    private val managerJob = Job(scope.coroutineContext[Job])
    private val managerScope = scope + managerJob + Dispatchers.IO

    fun shutdown() {
        managerJob.cancel()
    }
}
```

### Correct Use of NonCancellable

```kotlin
// ❌ wrapping the entire coroutine in withContext(NonCancellable) makes it uncancellable
viewModelScope.launch {
    withContext(NonCancellable) { // Entire block is uncancellable!
        val data = repo.fetchData() // Cannot be cancelled
        db.saveData(data) // Cannot be cancelled
        analytics.track("saved")
    }
}

// ✅ NonCancellable only for cleanup
viewModelScope.launch {
    try {
        val data = repo.fetchData()
        db.saveData(data)
    } catch (e: CancellationException) {
        throw e
    } finally {
        withContext(NonCancellable) {
            db.cleanup() // Only cleanup is uncancellable
        }
    }
}
```

---

## Flow Pitfalls

### Confusing Cold and Hot Flows

```kotlin
// ❌ every collect re-runs the flow {} block (cold-flow behavior misunderstood)
val userFlow = flow {
    emit(api.fetchUser()) // Called once per collector!
}

// Two collectors = two network requests
lifecycleScope.launch { userFlow.collect { } }
lifecycleScope.launch { userFlow.collect { } }

// ✅ share data with StateFlow/SharedFlow (hot flows)
class MyViewModel(private val repo: Repository) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            _uiState.value = UiState.Success(repo.fetchUser())
        }
    }
}
// Multiple collectors share the same StateFlow
```

### Do Not Switch Context Inside flow {}

```kotlin
// ❌ using withContext inside a flow builder violates the constraint
val dataFlow = flow {
    withContext(Dispatchers.IO) { // IllegalStateException!
        emit(api.fetchData())
    }
}

// ✅ use the flowOn operator to switch upstream context
val dataFlow = flow {
    emit(api.fetchData()) // Runs on IO via flowOn
}.flowOn(Dispatchers.IO)

// ✅ or use channelFlow / callbackFlow when switching is needed
val dataFlow = channelFlow {
    withContext(Dispatchers.IO) {
        send(api.fetchData()) // send() is safe in channelFlow
    }
}
```

### collect Must Be Lifecycle-Aware

```kotlin
// ❌ collecting in Activity/Fragment without lifecycle awareness
lifecycleScope.launch {
    viewModel.uiState.collect { state ->
        binding.textView.text = state.title // Crash if view destroyed
    }
}

// ✅ in Fragment use viewLifecycleOwner.lifecycleScope + repeatOnLifecycle
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            binding.textView.text = state.title
        }
    }
}

// ✅ in Compose use collectAsStateWithLifecycle
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ...
}
```

### Exception Transparency: Use the catch Operator

```kotlin
// ❌ try-catch around collect also catches downstream exceptions
viewModelScope.launch {
    try {
        dataFlow.collect { data ->
            processData(data)
        }
    } catch (e: Exception) {
        // This also catches exceptions from processData, not just upstream
        showError(e)
    }
}

// ✅ use the catch operator to preserve exception transparency
viewModelScope.launch {
    dataFlow
        .catch { e -> showError(e) } // Only catches upstream exceptions
        .collect { data ->
            processData(data) // Exceptions here propagate normally
        }
}
```

### Choosing StateFlow vs SharedFlow

```kotlin
// ❌ using SharedFlow to simulate StateFlow loses latest-value semantics
private val _state = MutableSharedFlow<UiState>()
val state: SharedFlow<UiState> = _state

// ✅ UI state uses StateFlow: always has a value; new subscribers get the latest immediately
class MyViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
}

// ✅ one-shot events use SharedFlow + replay(0)
class MyViewModel : ViewModel() {
    private val _navigationEvent = MutableSharedFlow<NavTarget>(extraBufferCapacity = 1)
    val navigationEvent: SharedFlow<NavTarget> = _navigationEvent.asSharedFlow()

    fun navigate(target: NavTarget) {
        _navigationEvent.tryEmit(target)
    }
}

// ✅ Channel for one-shot events (alternative)
private val _navigationEvent = Channel<NavTarget>(Channel.BUFFERED)
val navigationEvent = _navigationEvent.receiveAsFlow()
```

---

## Jetpack Compose Recomposition

### Unstable Parameters Cause Extra Recomposition

```kotlin
// ❌ unstable class as a parameter; Compose cannot tell if it changed
data class UserProfile(
    val name: String,
    val friends: List<String>, // Unstable! List is not @Stable
)

@Composable
fun ProfileCard(profile: UserProfile) { // Recomposes even if profile didn't change
    Text(profile.name)
}

// ✅ mark with @Immutable or use a stable collection type
@Immutable
data class UserProfile(
    val name: String,
    val friends: ImmutableList<String>, // kotlinx.collections.immutable
)

// ✅ or extract unstable properties into separate parameters
@Composable
fun ProfileCard(
    name: String, // Stable: String is primitive
    friendCount: Int, // Stable: Int is primitive
) {
    Text(name)
    Text("$friendCount friends")
}
```

### Unstable Lambdas and Memoization

```kotlin
// ❌ every recomposition creates a new Lambda, causing unnecessary child recomposition
@Composable
fun MyScreen(viewModel: MyViewModel) {
    LazyColumn {
        items(items, key = { it.id }) { item ->
            ItemRow(
                item = item,
                onClick = { viewModel.handleClick(item.id) } // New lambda each recomposition!
            )
        }
    }
}

// ✅ wrap Lambdas with remember, or expose a stable callback from the ViewModel
@Composable
fun MyScreen(viewModel: MyViewModel) {
    LazyColumn {
        items(items, key = { it.id }) { item ->
            ItemRow(
                item = item,
                onClick = remember(item.id) { { viewModel.handleClick(item.id) } }
            )
        }
    }
}
```

### Use derivedStateOf to Avoid High-Frequency Recomposition

```kotlin
// ❌ every scroll recomposes the whole composable
@Composable
fun ScrollToTopButton(lazyListState: LazyListState) {
    val showButton = lazyListState.firstVisibleItemIndex > 0 // Recomposes on every scroll
    if (showButton) {
        Button(onClick = { /* scroll to top */ }) {
            Text("Top")
        }
    }
}

// ✅ use derivedStateOf so recomposition happens only when the result changes
@Composable
fun ScrollToTopButton(lazyListState: LazyListState) {
    val showButton by remember {
        derivedStateOf { lazyListState.firstVisibleItemIndex > 0 }
    }
    if (showButton) {
        Button(onClick = { /* scroll to top */ }) {
            Text("Top")
        }
    }
}
```

### Do Not Run Side Effects in the Composable Body

```kotlin
// ❌ triggering side effects directly in the Composable body runs on every recomposition
@Composable
fun MyScreen(userId: String, viewModel: MyViewModel) {
    viewModel.loadUser(userId) // Called on every recomposition!
    val user by viewModel.user.collectAsStateWithLifecycle()
    Text(user?.name ?: "Loading...")
}

// ✅ use LaunchedEffect to run side effects when a key changes
@Composable
fun MyScreen(userId: String, viewModel: MyViewModel) {
    LaunchedEffect(userId) {
        viewModel.loadUser(userId) // Only when userId changes
    }
    val user by viewModel.user.collectAsStateWithLifecycle()
    Text(user?.name ?: "Loading...")
}

// ✅ one-time initialization with remember { ... }
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val initialData = remember { viewModel.getInitialData() }
}
```

### State Hoisting

```kotlin
// ❌ state and logic coupled inside the Composable; hard to reuse and test
@Composable
fun ToggleButton() {
    var isChecked by remember { mutableStateOf(false) }
    Switch(
        checked = isChecked,
        onCheckedChange = { isChecked = it }
    )
}

// ✅ state hoisting: the caller controls state
@Composable
fun ToggleButton(
    isChecked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    modifier: Modifier = Modifier,
) {
    Switch(
        checked = isChecked,
        onCheckedChange = onCheckedChange,
        modifier = modifier,
    )
}

// ✅ caller holds the state
@Composable
fun ParentScreen() {
    var enabled by rememberSaveable { mutableStateOf(false) }
    ToggleButton(
        isChecked = enabled,
        onCheckedChange = { enabled = it },
    )
}
```

---

## Null Safety Patterns

### Avoid Non-Null Assertions !!

```kotlin
// ❌ non-null assertion: NPE if null
val user = getUser()!!
val name = user.name!!

// ✅ safe call + Elvis
val name = getUser()?.name ?: "Unknown"

// ✅ requireNotNull provides a meaningful error message
val user = requireNotNull(getUser()) { "User must not be null at this point" }

// ✅ early return
fun process(user: User?) {
    val nonNullUser = user ?: return
    nonNullUser.doSomething()
}
```

### lateinit vs nullable vs lazy

```kotlin
// ❌ lateinit for a value that might be null (wrong semantics)
lateinit var optionalConfig: Config // Might never be set

// ✅ lateinit for values that are guaranteed to be initialized before use
class MyActivity : AppCompatActivity() {
    lateinit var binding: ActivityMainBinding // Set in onCreate

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
    }
}

// ✅ choose nullable vs lateinit based on initialization timing
// lateinit: lifecycle guarantees initialization before use
// nullable: may or may not be initialized; needs null checks
// lazy: initialized on first access

class MyViewModel(private val repo: Repository) : ViewModel() {
    // lazy: initialized on first access; thread-safe
    val expensiveObject by lazy { ExpensiveObject(repo) }

    // nullable: may never be initialized
    var cachedData: Data? = null
        private set
}
```

### Java Interop: Platform Type Leakage

```kotlin
// ❌ Java returns a platform type (may be null); Kotlin treats it as non-null
// Java:
// public User getUser() { return null; }
val name: String = javaService.getUser().name // NPE!

// ✅ receive Java return values as nullable types
val user: User? = javaService.getUser()
val name = user?.name ?: "Unknown"

// ✅ wrap Java APIs on the Kotlin side with safe types
class SafeUserService(private val delegate: JavaUserService) {
    fun getUser(): User? = delegate.getUser() // Explicitly nullable
}
```

---

## Memory Leaks

### Avoid Capturing Context/View in Long-Lived Coroutines

```kotlin
// ❌ coroutine captures Activity Context; Activity cannot be GC'd after destroy
class MyActivity : AppCompatActivity() {
    fun loadData() {
        // Leaking Activity via coroutine
        GlobalScope.launch {
            val data = repo.fetchData()
            // 'this' (Activity) is captured
            binding.textView.text = data // Activity leaked!
        }
    }
}

// ✅ use viewModelScope + lifecycle awareness
class MyViewModel(private val repo: Repository) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun loadData() {
        viewModelScope.launch {
            val data = repo.fetchData()
            _uiState.value = UiState.Success(data) // No Activity reference
        }
    }
}
```

### Unregister Listeners

```kotlin
// ❌ registering a listener but never unregistering
class MyFragment : Fragment() {
    private val sensorListener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) { }
        override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) { }
    }

    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(sensorListener, sensor, SensorManager.SENSOR_DELAY_UI)
        // Never unregistered!
    }
}

// ✅ unregister in onPause/onDestroyView
override fun onResume() {
    super.onResume()
    sensorManager.registerListener(sensorListener, sensor, SensorManager.SENSOR_DELAY_UI)
}

override fun onPause() {
    super.onPause()
    sensorManager.unregisterListener(sensorListener)
}
```

### Cancel Custom CoroutineScopes

```kotlin
// ❌ creating a CoroutineScope but never cancelling it
class MyManager(private val scope: CoroutineScope) {
    private val job = SupervisorJob()
    private val managerScope = scope + job + Dispatchers.IO

    fun start() {
        managerScope.launch {
            while (isActive) {
                pollServer()
                delay(5000)
            }
        }
    }
    // Never cancelled! job lives forever.
}

// ✅ provide a shutdown method and cancel the Job
class MyManager(private val scope: CoroutineScope) {
    private val job = SupervisorJob()
    private val managerScope = scope + job + Dispatchers.IO

    fun start() {
        managerScope.launch {
            while (isActive) {
                pollServer()
                delay(5000)
            }
        }
    }

    fun shutdown() {
        job.cancel()
    }
}

// ✅ in a ViewModel just use the built-in viewModelScope; do not manage lifetime yourself
class MyViewModel : ViewModel() {
    private val scope = viewModelScope + Dispatchers.IO
    // Automatically cancelled when ViewModel is cleared
}
```

---

## Architecture: ViewModel and Repository

### ViewModel Must Not Expose Mutable State

```kotlin
// ❌ exposing MutableStateFlow directly; outsiders can mutate freely
class MyViewModel : ViewModel() {
    val uiState = MutableStateFlow<UiState>(UiState.Loading) // Mutable!

    fun load() {
        viewModelScope.launch {
            uiState.value = UiState.Success(repo.fetchData())
        }
    }
}

// ✅ expose an immutable interface; keep the mutable version private
class MyViewModel(private val repo: Repository) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun load() {
        viewModelScope.launch {
            _uiState.value = UiState.Success(repo.fetchData())
        }
    }
}
```

### Push Business Logic Down into the Repository

```kotlin
// ❌ ViewModel contains data processing and business rules
class UserViewModel(private val api: Api) : ViewModel() {
    private val _users = MutableStateFlow<List<User>>(emptyList())
    val users: StateFlow<List<User>> = _users.asStateFlow()

    fun loadUsers() {
        viewModelScope.launch {
            val raw = api.getUsers()
            val filtered = raw.filter { it.isActive }
            val sorted = filtered.sortedBy { it.name.lowercase() }
            val enriched = sorted.map { user ->
                user.copy(displayName = "${user.firstName} ${user.lastName}")
            }
            _users.value = enriched
        }
    }
}

// ✅ ViewModel only manages state; logic lives in the Repository
class UserRepository(private val api: Api) {
    suspend fun getActiveUsersSorted(): List<User> {
        return api.getUsers()
            .filter { it.isActive }
            .sortedBy { it.name.lowercase() }
            .map { it.copy(displayName = "${it.firstName} ${it.lastName}") }
    }
}

class UserViewModel(private val repo: UserRepository) : ViewModel() {
    private val _users = MutableStateFlow<List<User>>(emptyList())
    val users: StateFlow<List<User>> = _users.asStateFlow()

    fun loadUsers() {
        viewModelScope.launch {
            _users.value = repo.getActiveUsersSorted()
        }
    }
}
```

### Single Source of Truth (Offline-First)

```kotlin
// ❌ ViewModel fetches from the network directly; no cache; offline unavailable
class MyViewModel(private val api: Api) : ViewModel() {
    fun load() {
        viewModelScope.launch {
            _uiState.value = UiState.Success(api.fetchData())
        }
    }
}

// ✅ Repository is the single source of truth; show local cache first, then refresh from network
class MyRepository(
    private val api: Api,
    private val dao: DataDao,
) {
    val data: Flow<List<Data>> = dao.getAll()
        .map { entities -> entities.map { it.toDomain() } }

    suspend fun refresh() {
        val remote = api.fetchData()
        dao.replaceAll(remote.map { it.toEntity() })
    }
}

class MyViewModel(private val repo: MyRepository) : ViewModel() {
    val uiState = repo.data.map { UiState.Success(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), UiState.Loading)

    fun refresh() {
        viewModelScope.launch { repo.refresh() }
    }
}
```

### Use Cases for Complex Business Logic

```kotlin
// ❌ Repository method names become verb phrases; responsibilities bloat
class OrderRepository {
    suspend fun validateAndSubmitOrder(order: Order) { }
    suspend fun calculateOrderTotalWithDiscounts(order: Order): Money { }
    suspend fun checkInventoryAndReserve(items: List<Item>) { }
}

// ✅ use a Use Case to encapsulate complex business logic; Repository only does data access
class SubmitOrderUseCase(
    private val orderRepo: OrderRepository,
    private val inventoryRepo: InventoryRepository,
    private val paymentRepo: PaymentRepository,
) {
    suspend operator fun invoke(order: Order): Result<OrderConfirmation> {
        val validated = order.validate()
        inventoryRepo.reserve(validated.items)
        val total = CalculateOrderTotalUseCase().invoke(validated)
        return paymentRepo.charge(total).map { confirmation ->
            orderRepo.save(validated.copy(status = OrderStatus.CONFIRMED))
            confirmation
        }
    }
}

class OrderRepository {
    suspend fun save(order: Order) { }
    suspend fun getById(id: String): Order? { }
    fun observeOrders(): Flow<List<Order>> { }
}
```

---

## Sealed Classes and State Management

### Model UI State So Impossible States Cannot Be Represented

```kotlin
// ❌ nullable combinations for state can produce invalid combinations
data class UiState(
    val isLoading: Boolean = false,
    val data: List<Item>? = null,
    val error: String? = null,
)
// Invalid: isLoading=true AND error != null
// Invalid: data != null AND error != null

// ✅ model with a sealed class; each state is mutually exclusive
sealed interface UiState {
    data object Loading : UiState
    data class Success(val data: List<Item>) : UiState
    data class Error(val message: String, val cause: Throwable? = null) : UiState
}

class MyViewModel(private val repo: Repository) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
}

// ✅ exhaustive when in Compose
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    when (state) {
        is UiState.Loading -> CircularProgressIndicator()
        is UiState.Success -> DataList((state as UiState.Success).data)
        is UiState.Error -> ErrorMessage((state as UiState.Error).message)
    }
}
```

### Modeling Navigation Events

```kotlin
// ❌ enums or strings for navigation events cannot carry parameters
sealed class NavEvent {
    object ToDetail : NavEvent()
    object ToSettings : NavEvent()
}
// How to pass orderId to ToDetail?

// ✅ sealed class carries type-safe parameters
sealed interface NavEvent {
    data class ToDetail(val orderId: String) : NavEvent
    data class ToSettings(val tab: SettingsTab) : NavEvent
    data class ToProfile(val userId: String, val mode: ProfileMode) : NavEvent
}

// ✅ handle navigation events
navController.handleNavEvent { event ->
    when (event) {
        is NavEvent.ToDetail -> navController.navigate(DetailRoute(event.orderId))
        is NavEvent.ToSettings -> navController.navigate(SettingsRoute(event.tab))
        is NavEvent.ToProfile -> navController.navigate(ProfileRoute(event.userId, event.mode))
    }
}
```

### Wrapping Network Results

```kotlin
// ❌ Result? or nullable network results lose error information
suspend fun fetchUser(id: String): User? {
    return try {
        api.getUser(id)
    } catch (e: Exception) {
        null // What went wrong?
    }
}

// ✅ wrap network results with a sealed class
sealed interface NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>
    data class Error(val code: Int, val message: String) : NetworkResult<Nothing>
    data class Exception(val cause: Throwable) : NetworkResult<Nothing>
}

suspend fun fetchUser(id: String): NetworkResult<User> {
    return try {
        val response = api.getUser(id)
        if (response.isSuccessful) {
            NetworkResult.Success(response.body()!!)
        } else {
            NetworkResult.Error(response.code(), response.message())
        }
    } catch (e: Exception) {
        NetworkResult.Exception(e)
    }
}

// ✅ map to UI state in the ViewModel
fun loadUser(id: String) {
    viewModelScope.launch {
        when (val result = repo.fetchUser(id)) {
            is NetworkResult.Success -> _uiState.value = UiState.Success(result.data)
            is NetworkResult.Error -> _uiState.value = UiState.Error("Server error: ${result.code}")
            is NetworkResult.Exception -> _uiState.value = UiState.Error(result.cause.message ?: "Unknown")
        }
    }
}
```

---

## Review Checklist

### Coroutines

- [ ] Do not use `GlobalScope`; use `viewModelScope` / `lifecycleScope`
- [ ] `CancellationException` is rethrown correctly, not swallowed
- [ ] CPU-bound work uses `Dispatchers.Default`; I/O uses `Dispatchers.IO`
- [ ] Long-running CPU work periodically calls `ensureActive()` or `yield()`
- [ ] Blocking calls are wrapped with `runInterruptible`
- [ ] Do not use `Job()` to break parent-child coroutine relationships
- [ ] `NonCancellable` is used only for cleanup in `finally` blocks
- [ ] Use `launch` when no return value is needed; use `async` for parallel results

### Flow

- [ ] Understand cold flows (`flow {}`) vs hot flows (`StateFlow`/`SharedFlow`)
- [ ] Do not use `withContext` inside a `flow {}` builder; use the `flowOn` operator
- [ ] `collect` is paired with `repeatOnLifecycle` or `collectAsStateWithLifecycle`
- [ ] Exception handling uses the `.catch` operator, not `try-catch` around `collect`
- [ ] UI state uses `StateFlow`; one-shot events use `SharedFlow` or `Channel`

### Compose

- [ ] Composable parameters use stable types to avoid unnecessary recomposition
- [ ] Lambda parameters are wrapped with `remember` to avoid new instances each recomposition
- [ ] Derived state uses `derivedStateOf` to avoid high-frequency recomposition
- [ ] Side effects use `LaunchedEffect` / `SideEffect`; do not call them directly in the body
- [ ] State is correctly hoisted; Composables are stateless and reusable

### Null Safety

- [ ] Do not abuse non-null assertions `!!`; use safe calls `?.` or Elvis `?:`
- [ ] `lateinit` is only for properties whose lifecycle guarantees initialization
- [ ] Java interop return values are received as nullable types
- [ ] `lazy` is used for expensive objects initialized on first access

### Memory Leaks

- [ ] Coroutines do not capture short-lived objects like `Context` / `View`
- [ ] Listeners are correctly unregistered in `onPause` / `onDestroyView`
- [ ] Custom `CoroutineScope`s provide a cancellation mechanism
- [ ] Singletons do not hold `Activity` / `Fragment` references

### Architecture

- [ ] ViewModel does not expose `MutableStateFlow` / `MutableLiveData`; use immutable interfaces
- [ ] Business logic lives in Repository / Use Case; ViewModel only manages state
- [ ] Offline-first: Repository is the single source of truth
- [ ] Complex business logic is encapsulated in dedicated Use Case classes

### Sealed Classes and State

- [ ] UI state is modeled with sealed classes so impossible states cannot be expressed
- [ ] Navigation events use sealed classes with type-safe parameters
- [ ] Network results are wrapped with sealed classes without losing error information
- [ ] `when` expressions cover all branches (exhaustive check)
