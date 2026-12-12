# Review Priorities

## CRITICAL — Safety
null in Scala code: Any null value in a .scala file is a code smell. Should be Option, Either, or a sealed ADT case
SQL string interpolation: s"SELECT * FROM ${table}" in database code — must use Doobie sql"" interpolator or Slick type-safe queries
Blocking on compute pool: Thread.sleep, scala.io.Source.fromFile, Files.readAllBytes without IO.blocking / ZIO.blocking
!! (null assertion) in Scala code that crosses Kotlin boundaries — flag and replace with Option

## HIGH — Correctness
Incomplete pattern matches: match on a sealed type without exhaustive cases (or wildcard case _ hiding real cases)
Future in library code without ExecutionContext propagation: Hardcoded ExecutionContext.global — should be injected
CancellationException swallowed: handleError or recover that catches CancellationException / InterruptedException — breaks Cats Effect cancellation protocol
var without justification: Mutable var fields in case classes or companion objects
Untyped Any in public API: Method signatures returning or accepting Any
runBlocking / unsafeRunSync in production code: Only acceptable at the main entry point

## MEDIUM — Idioms
Nested flatMap (>2 levels): Should be a for-comprehension
if (opt.isDefined) opt.get else ...: Should be opt.map(...).getOrElse(...)
try/catch around Java I/O: Should use Try(...) or IO.blocking
Missing type annotations on public methods: Return type should be explicit
throw for business errors: Should return Either[AppError, A]
object with mutable state: Global mutable var in object — concurrency-unsafe

## LOW — Style
_root_. or fully qualified names where an import would be clearer
Long for-comprehensions (>5 steps) — consider breaking into named helper methods
Missing scaladoc on public API methods in library code

## Review Workflow
Read all changed Scala files — git diff --staged --name-only | grep '\.scala$'
Check for null/var/throw — grep -n 'null\|var \|throw ' <file>
Check for blocking in IO context — look for Thread.sleep, Source.fromFile, raw Future
Check for pattern match completeness — sealed types should have exhaustive matches
Check effect discipline — runBlocking/unsafeRunSync only at entrypoints
