# Rust Code Review Guide

> Rust code review guide. The compiler catches memory-safety issues, but reviewers must focus on what the compiler cannot detect—business logic, API design, performance, cancel safety, and maintainability.

## Table of Contents

- [Ownership and Borrowing](#ownership-and-borrowing)
- [Unsafe Code Review](#unsafe-code-reviewmost-important)
- [Async Code](#async-code)
- [Cancel Safety](#cancel-safety)
- [spawn vs await](#spawn-vs-await)
- [Error Handling](#error-handling)
- [Performance](#performance)
- [Trait Design](#trait-design)
- [Review Checklist](#rust-review-checklist)

---

## Ownership and Borrowing

### Avoid Unnecessary clone()

```rust
// ❌ clone() is "Rust duct tape"—used to bypass the borrow checker
fn bad_process(data: &Data) -> Result<()> {
    let owned = data.clone();  // why is clone needed?
    expensive_operation(owned)
}

// ✅ When reviewing, ask: is the clone necessary? Can we borrow instead?
fn good_process(data: &Data) -> Result<()> {
    expensive_operation(data)  // pass a reference
}

// ✅ If clone is truly needed, add a comment explaining why
fn justified_clone(data: &Data) -> Result<()> {
    // Clone needed: data will be moved to spawned task
    let owned = data.clone();
    tokio::spawn(async move {
        process(owned).await
    });
    Ok(())
}
```

### Using Arc<Mutex<T>>

```rust
// ❌ Arc<Mutex<T>> may hide unnecessary shared state
struct BadService {
    cache: Arc<Mutex<HashMap<String, Data>>>,  // do we really need sharing?
}

// ✅ Consider whether sharing is needed, or redesign to avoid it
struct GoodService {
    cache: HashMap<String, Data>,  // single owner
}

// ✅ If concurrent access is truly required, consider a better structure
use dashmap::DashMap;

struct ConcurrentService {
    cache: DashMap<String, Data>,  // finer-grained locking
}
```

### Cow (Copy-on-Write) Pattern

```rust
use std::borrow::Cow;

// ❌ always allocating a new string
fn bad_process_name(name: &str) -> String {
    if name.is_empty() {
        "Unknown".to_string()  // allocates
    } else {
        name.to_string()  // unnecessary allocation
    }
}

// ✅ use Cow to avoid unnecessary allocation
fn good_process_name(name: &str) -> Cow<'_, str> {
    if name.is_empty() {
        Cow::Borrowed("Unknown")  // static string, no allocation
    } else {
        Cow::Borrowed(name)  // borrow the original data
    }
}

// ✅ allocate only when mutation is required
fn normalize_name(name: &str) -> Cow<'_, str> {
    if name.chars().any(|c| c.is_uppercase()) {
        Cow::Owned(name.to_lowercase())  // needs mutation; allocate
    } else {
        Cow::Borrowed(name)  // no mutation; borrow
    }
}
```

---

## Unsafe Code Review (Most Important!)

### Basic Requirements

```rust
// ❌ unsafe without safety documentation—this is a red flag
unsafe fn bad_transmute<T, U>(t: T) -> U {
    std::mem::transmute(t)
}

// ✅ every unsafe must explain: why is it safe? what invariants?
/// Transmutes `T` to `U`.
///
/// # Safety
///
/// - `T` and `U` must have the same size and alignment
/// - `T` must be a valid bit pattern for `U`
/// - The caller ensures no references to `t` exist after this call
unsafe fn documented_transmute<T, U>(t: T) -> U {
    // SAFETY: Caller guarantees size/alignment match and bit validity
    std::mem::transmute(t)
}
```

### Unsafe Block Comments

```rust
// ❌ unsafe block with no explanation
fn bad_get_unchecked(slice: &[u8], index: usize) -> u8 {
    unsafe { *slice.get_unchecked(index) }
}

// ✅ every unsafe block must have a SAFETY comment
fn good_get_unchecked(slice: &[u8], index: usize) -> u8 {
    debug_assert!(index < slice.len(), "index out of bounds");
    // SAFETY: We verified index < slice.len() via debug_assert.
    // In release builds, callers must ensure valid index.
    unsafe { *slice.get_unchecked(index) }
}

// ✅ encapsulate unsafe behind a safe API
pub fn checked_get(slice: &[u8], index: usize) -> Option<u8> {
    if index < slice.len() {
        // SAFETY: bounds check performed above
        Some(unsafe { *slice.get_unchecked(index) })
    } else {
        None
    }
}
```

### Common unsafe Patterns

```rust
// ✅ FFI boundary
extern "C" {
    fn external_function(ptr: *const u8, len: usize) -> i32;
}

pub fn safe_wrapper(data: &[u8]) -> Result<i32, Error> {
    // SAFETY: data.as_ptr() is valid for data.len() bytes,
    // and external_function only reads from the buffer.
    let result = unsafe {
        external_function(data.as_ptr(), data.len())
    };
    if result < 0 {
        Err(Error::from_code(result))
    } else {
        Ok(result)
    }
}

// ✅ unsafe on a performance-critical path
pub fn fast_copy(src: &[u8], dst: &mut [u8]) {
    assert_eq!(src.len(), dst.len(), "slices must be equal length");
    // SAFETY: src and dst are valid slices of equal length,
    // and dst is mutable so no aliasing.
    unsafe {
        std::ptr::copy_nonoverlapping(
            src.as_ptr(),
            dst.as_mut_ptr(),
            src.len()
        );
    }
}
```

---

## Async Code

> 📖 For general concurrency patterns and cross-language examples, see [Async & Concurrency Cross-Language Guide](cross-cutting/async-concurrency-patterns.md)

### Avoid Blocking Operations

```rust
// ❌ blocking in an async context—starves other tasks
async fn bad_async() {
    let data = std::fs::read_to_string("file.txt").unwrap();  // blocks!
    std::thread::sleep(Duration::from_secs(1));  // blocks!
}

// ✅ use async APIs
async fn good_async() -> Result<String> {
    let data = tokio::fs::read_to_string("file.txt").await?;
    tokio::time::sleep(Duration::from_secs(1)).await;
    Ok(data)
}

// ✅ if you must use blocking work, use spawn_blocking
async fn with_blocking() -> Result<Data> {
    let result = tokio::task::spawn_blocking(|| {
        // blocking work is safe here
        expensive_cpu_computation()
    }).await?;
    Ok(result)
}
```

### Mutex and .await

```rust
// ❌ holding std::sync::Mutex across .await—may deadlock
async fn bad_lock(mutex: &std::sync::Mutex<Data>) {
    let guard = mutex.lock().unwrap();
    async_operation().await;  // waiting while holding the lock!
    process(&guard);
}

// ✅ Option 1: minimize lock scope
async fn good_lock_scoped(mutex: &std::sync::Mutex<Data>) {
    let data = {
        let guard = mutex.lock().unwrap();
        guard.clone()  // release the lock immediately
    };
    async_operation().await;
    process(&data);
}

// ✅ Option 2: use tokio::sync::Mutex (safe across await)
async fn good_lock_tokio(mutex: &tokio::sync::Mutex<Data>) {
    let guard = mutex.lock().await;
    async_operation().await;  // OK: tokio Mutex is designed for use across await
    process(&guard);
}

// 💡 Selection guide:
// - std::sync::Mutex: low contention, short critical sections, never across await
// - tokio::sync::Mutex: need to hold across await, high-contention scenarios
```

### Async Trait Methods

```rust
// ❌ pitfalls of async trait methods (older versions)
#[async_trait]
trait BadRepository {
    async fn find(&self, id: i64) -> Option<Entity>;  // implicit Box
}

// ✅ Rust 1.75+: native async trait methods
trait Repository {
    async fn find(&self, id: i64) -> Option<Entity>;

    // return a concrete Future type to avoid allocation
    fn find_many(&self, ids: &[i64]) -> impl Future<Output = Vec<Entity>> + Send;
}

// ✅ for dyn scenarios
trait DynRepository: Send + Sync {
    fn find(&self, id: i64) -> Pin<Box<dyn Future<Output = Option<Entity>> + Send + '_>>;
}
```

---

## Cancel Safety

### What Is Cancel Safety

```rust
// When a Future is dropped at an .await point, what state is it in?
// Cancel-safe Future: safe to cancel at any await point
// Cancel-unsafe Future: cancellation may lose data or leave inconsistent state

// ❌ cancel-unsafe example
async fn cancel_unsafe(conn: &mut Connection) -> Result<()> {
    let data = receive_data().await;  // if cancelled here...
    conn.send_ack().await;  // ...ack is never sent; data may be lost
    Ok(())
}

// ✅ cancel-safe version
async fn cancel_safe(conn: &mut Connection) -> Result<()> {
    // use a transaction or atomic operation to keep consistency
    let transaction = conn.begin_transaction().await?;
    let data = receive_data().await;
    transaction.commit_with_ack(data).await?;  // atomic operation
    Ok(())
}
```

### Cancel Safety in select!

```rust
use tokio::select;

// ❌ using a cancel-unsafe Future inside select!
async fn bad_select(stream: &mut TcpStream) {
    let mut buffer = vec![0u8; 1024];
    loop {
        select! {
            // read_exact is not cancel-safe: if timeout wins first,
            // bytes already read into buffer are discarded with the Future
            result = stream.read_exact(&mut buffer) => {
                result?;
                handle_data(&buffer);
            }
            _ = tokio::time::sleep(Duration::from_secs(5)) => {
                println!("Timeout");
            }
        }
    }
}

// ✅ use a cancel-safe API
async fn good_select(stream: &mut TcpStream) {
    let mut buffer = vec![0u8; 1024];
    loop {
        select! {
            // read is cancel-safe: unread data stays in the stream if cancelled
            // when you truly need a fixed-length read, move read_exact into a
            // separate task and select! on its JoinHandle so cancel does not drop bytes
            result = stream.read(&mut buffer) => {
                match result {
                    Ok(0) => break,  // EOF
                    Ok(n) => handle_data(&buffer[..n]),
                    Err(e) => return Err(e),
                }
            }
            _ = tokio::time::sleep(Duration::from_secs(5)) => {
                println!("Timeout, retrying...");
            }
        }
    }
}

// ✅ use tokio::pin! so the Future can be safely reused
async fn pinned_select() {
    let sleep = tokio::time::sleep(Duration::from_secs(10));
    tokio::pin!(sleep);

    loop {
        select! {
            _ = &mut sleep => {
                println!("Timer elapsed");
                break;
            }
            data = receive_data() => {
                process(data).await;
                // sleep keeps counting down and is not reset
            }
        }
    }
}
```

### Document Cancel Safety

```rust
/// Reads a complete message from the stream.
///
/// # Cancel Safety
///
/// This method is **not** cancel safe. If cancelled while reading,
/// partial data may be lost and the stream state becomes undefined.
/// Use `read_message_cancel_safe` if cancellation is expected.
async fn read_message(stream: &mut TcpStream) -> Result<Message> {
    let len = stream.read_u32().await?;
    let mut buffer = vec![0u8; len as usize];
    stream.read_exact(&mut buffer).await?;
    Ok(Message::from_bytes(&buffer))
}

/// Reads a message with cancel safety.
///
/// # Cancel Safety
///
/// This method is cancel safe. If cancelled, any partial data
/// is preserved in the internal buffer for the next call.
async fn read_message_cancel_safe(reader: &mut BufferedReader) -> Result<Message> {
    reader.read_message_buffered().await
}
```

---

## spawn vs await

### When to Use spawn

```rust
// ❌ unnecessary spawn—adds overhead and loses structured concurrency
async fn bad_unnecessary_spawn() {
    let handle = tokio::spawn(async {
        simple_operation().await
    });
    handle.await.unwrap();  // why not await directly?
}

// ✅ await simple operations directly
async fn good_direct_await() {
    simple_operation().await;
}

// ✅ spawn for true parallel execution
async fn good_parallel_spawn() {
    let task1 = tokio::spawn(fetch_from_service_a());
    let task2 = tokio::spawn(fetch_from_service_b());

    // both requests run in parallel
    let (result1, result2) = tokio::try_join!(task1, task2)?;
}

// ✅ spawn for background work (fire-and-forget)
async fn good_background_spawn() {
    // start background work without waiting for completion
    tokio::spawn(async {
        cleanup_old_sessions().await;
        log_metrics().await;
    });

    // continue with other work
    handle_request().await;
}
```

### spawn's 'static Requirement

```rust
// ❌ Futures passed to spawn must be 'static
async fn bad_spawn_borrow(data: &Data) {
    tokio::spawn(async {
        process(data).await;  // Error: `data` is not 'static
    });
}

// ✅ Option 1: clone the data
async fn good_spawn_clone(data: &Data) {
    let owned = data.clone();
    tokio::spawn(async move {
        process(&owned).await;
    });
}

// ✅ Option 2: share with Arc
async fn good_spawn_arc(data: Arc<Data>) {
    let data = Arc::clone(&data);
    tokio::spawn(async move {
        process(&data).await;
    });
}

// ✅ Option 3: use scoped tasks (tokio-scoped or async-scoped)
async fn good_scoped_spawn(data: &Data) {
    // assuming the async-scoped crate
    async_scoped::scope(|s| async {
        s.spawn(async {
            process(data).await;  // borrowing is allowed
        });
    }).await;
}
```

### JoinHandle Error Handling

```rust
// ❌ ignoring spawn errors
async fn bad_ignore_spawn_error() {
    let handle = tokio::spawn(async {
        risky_operation().await
    });
    let _ = handle.await;  // ignores panic and errors
}

// ✅ handle JoinHandle results correctly
async fn good_handle_spawn_error() -> Result<()> {
    let handle = tokio::spawn(async {
        risky_operation().await
    });

    match handle.await {
        Ok(Ok(result)) => {
            // task completed successfully
            process_result(result);
            Ok(())
        }
        Ok(Err(e)) => {
            // error from inside the task
            Err(e.into())
        }
        Err(join_err) => {
            // task panicked or was cancelled
            if join_err.is_panic() {
                error!("Task panicked: {:?}", join_err);
            }
            Err(anyhow!("Task failed: {}", join_err))
        }
    }
}
```

### Structured Concurrency vs spawn

```rust
// ✅ prefer join! (structured concurrency)
async fn structured_concurrency() -> Result<(A, B, C)> {
    // all tasks share one scope
    // if any fails, the others are cancelled
    tokio::try_join!(
        fetch_a(),
        fetch_b(),
        fetch_c()
    )
}

// ✅ when using spawn, consider task lifetime
struct TaskManager {
    handles: Vec<JoinHandle<()>>,
}

impl TaskManager {
    async fn shutdown(self) {
        // graceful shutdown: wait for all tasks
        for handle in self.handles {
            if let Err(e) = handle.await {
                error!("Task failed during shutdown: {}", e);
            }
        }
    }

    async fn abort_all(self) {
        // forced shutdown: cancel all tasks
        for handle in self.handles {
            handle.abort();
        }
    }
}
```

---

## Error Handling

> 📖 For general principles and cross-language examples, see [Error Handling Cross-Language Guide](cross-cutting/error-handling-principles.md)

### Library vs Application Error Types

```rust
// ❌ library code using anyhow—callers cannot match on errors
pub fn parse_config(s: &str) -> anyhow::Result<Config> { ... }

// ✅ libraries use thiserror; applications use anyhow
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("invalid syntax at line {line}: {message}")]
    Syntax { line: usize, message: String },
    #[error("missing required field: {0}")]
    MissingField(String),
    #[error(transparent)]
    Io(#[from] std::io::Error),
}

pub fn parse_config(s: &str) -> Result<Config, ConfigError> { ... }
```

### Preserve Error Context

```rust
// ❌ swallowing error context
fn bad_error() -> Result<()> {
    operation().map_err(|_| anyhow!("failed"))?;  // original error is lost
    Ok(())
}

// ✅ use context to preserve the error chain
fn good_error() -> Result<()> {
    operation().context("failed to perform operation")?;
    Ok(())
}

// ✅ use with_context for lazy evaluation
fn good_error_lazy() -> Result<()> {
    operation()
        .with_context(|| format!("failed to process file: {}", filename))?;
    Ok(())
}
```

### Error Type Design

```rust
// ✅ use #[source] to preserve the error chain
#[derive(Debug, thiserror::Error)]
pub enum ServiceError {
    #[error("database error")]
    Database(#[source] sqlx::Error),

    #[error("network error: {message}")]
    Network {
        message: String,
        #[source]
        source: reqwest::Error,
    },

    #[error("validation failed: {0}")]
    Validation(String),
}

// ✅ implement From for common conversions
impl From<sqlx::Error> for ServiceError {
    fn from(err: sqlx::Error) -> Self {
        ServiceError::Database(err)
    }
}
```

---

## Performance

### Avoid Unnecessary collect()

```rust
// ❌ unnecessary collect—intermediate allocation
fn bad_sum(items: &[i32]) -> i32 {
    items.iter()
        .filter(|x| **x > 0)
        .collect::<Vec<_>>()  // unnecessary!
        .iter()
        .sum()
}

// ✅ lazy iteration
fn good_sum(items: &[i32]) -> i32 {
    items.iter().filter(|x| **x > 0).copied().sum()
}
```

### String Concatenation

```rust
// ❌ string concatenation reallocates repeatedly in a loop
fn bad_concat(items: &[&str]) -> String {
    let mut s = String::new();
    for item in items {
        s = s + item;  // reallocates every time!
    }
    s
}

// ✅ preallocate or use join
fn good_concat(items: &[&str]) -> String {
    items.join("")
}

// ✅ preallocate with with_capacity
fn good_concat_capacity(items: &[&str]) -> String {
    let total_len: usize = items.iter().map(|s| s.len()).sum();
    let mut result = String::with_capacity(total_len);
    for item in items {
        result.push_str(item);
    }
    result
}

// ✅ use the write! macro
use std::fmt::Write;

fn good_concat_write(items: &[&str]) -> String {
    let mut result = String::new();
    for item in items {
        write!(result, "{}", item).unwrap();
    }
    result
}
```

### Avoid Unnecessary Allocation

```rust
// ❌ unnecessary Vec allocation
fn bad_check_any(items: &[Item]) -> bool {
    let filtered: Vec<_> = items.iter()
        .filter(|i| i.is_valid())
        .collect();
    !filtered.is_empty()
}

// ✅ use iterator methods
fn good_check_any(items: &[Item]) -> bool {
    items.iter().any(|i| i.is_valid())
}

// ❌ String::from for a static string
fn bad_static() -> String {
    String::from("error message")  // runtime allocation
}

// ✅ return &'static str
fn good_static() -> &'static str {
    "error message"  // no allocation
}
```

---

## Trait Design

### Avoid Over-Abstraction

```rust
// ❌ over-abstraction—this is not Java; you do not need an Interface for everything
trait Processor { fn process(&self); }
trait Handler { fn handle(&self); }
trait Manager { fn manage(&self); }  // too many traits

// ✅ create a trait only when polymorphism is needed
// concrete types are usually simpler and faster
struct DataProcessor {
    config: Config,
}

impl DataProcessor {
    fn process(&self, data: &Data) -> Result<Output> {
        // implement directly
    }
}
```

### Trait Objects vs Generics

```rust
// ❌ unnecessary trait object (dynamic dispatch)
fn bad_process(handler: &dyn Handler) {
    handler.handle();  // vtable call
}

// ✅ use generics (static dispatch, can inline)
fn good_process<H: Handler>(handler: &H) {
    handler.handle();  // may be inlined
}

// ✅ trait objects are appropriate for heterogeneous collections
fn store_handlers(handlers: Vec<Box<dyn Handler>>) {
    // need to store handlers of different types
}

// ✅ use impl Trait as a return type
fn create_handler() -> impl Handler {
    ConcreteHandler::new()
}
```

---

## Rust Review Checklist

### Issues the Compiler Cannot Catch

**Business Logic Correctness**
- [ ] Boundary conditions are handled correctly
- [ ] State-machine transitions are complete
- [ ] Race conditions under concurrency

**API Design**
- [ ] Public APIs are hard to misuse
- [ ] Type signatures clearly express intent
- [ ] Error type granularity is appropriate

### Ownership and Borrowing

- [ ] clone() is intentional, with a documented reason
- [ ] Does Arc<Mutex<T>> really need shared state?
- [ ] RefCell usage has a justified reason
- [ ] Lifetimes are not overly complex
- [ ] Consider Cow to avoid unnecessary allocation

### Unsafe Code (Most Important)

- [ ] Every unsafe block has a SAFETY comment
- [ ] unsafe fn has a # Safety documentation section
- [ ] Explains why it is safe, not only what it does
- [ ] Lists invariants that must be maintained
- [ ] The unsafe boundary is as small as possible
- [ ] Considered whether a safe alternative exists

### Async / Concurrency

- [ ] No blocking inside async (std::fs, thread::sleep)
- [ ] No holding std::sync locks across .await
- [ ] Spawned tasks satisfy 'static
- [ ] Lock acquisition order is consistent
- [ ] Channel buffer sizes are reasonable

### Cancel Safety

- [ ] Futures inside select! are cancel-safe
- [ ] Async functions document cancel safety
- [ ] Cancellation does not cause data loss or inconsistent state
- [ ] tokio::pin! is used correctly for Futures that must be reused

### spawn vs await

- [ ] spawn is used only when true parallelism is needed
- [ ] Simple operations await directly; do not spawn
- [ ] JoinHandle results from spawn are handled correctly
- [ ] Task lifetime and shutdown strategy are considered
- [ ] Prefer join!/try_join! for structured concurrency

### Error Handling

- [ ] Libraries: thiserror for structured errors
- [ ] Applications: anyhow + context
- [ ] No unwrap/expect in production code
- [ ] Error messages help debugging
- [ ] must_use return values are handled
- [ ] #[source] preserves the error chain

### Performance

- [ ] Avoid unnecessary collect()
- [ ] Pass large data by reference
- [ ] Strings use with_capacity or write!
- [ ] Reasonable choice of impl Trait vs Box<dyn Trait>
- [ ] Avoid allocation on hot paths
- [ ] Consider Cow to reduce cloning

### Code Quality

- [ ] cargo clippy with zero warnings
- [ ] cargo fmt formatting
- [ ] Documentation comments are complete
- [ ] Tests cover boundary conditions
- [ ] Public APIs have documentation examples
