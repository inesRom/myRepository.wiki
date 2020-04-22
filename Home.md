# Multithreading
	• A memory model is the conditions under which a write in one core is visible to another core.
	• ISAs will have their own memory model along with instructions called barriers or fences to get additional memory coordination guarantees.
	• Sequential consistency is where every read of a variable will see the last write to that value from any processor as if there is a sequential ordering to all instructions. This is not reality.
	• Actions by one thread might appear to execute in different orders from the perspective of different threads.
	• Happens-before relationship prevents reordering.
	• It is possible to piggyback on other synchronization that is forcing a happens-before ordering.
	• Unsafe-publication can occur if you don't have a happens-before relationship between thread B accessing a reference to an object thread A published.
	• static initialization happens before a class can be used by threads and is guarded by a lock. As a result, the statically initialized variable is visible to all threads.
Discussion
	• Piggybacking seems very cool and also very dangerous.
	• I wonder what visibility guarantees are given to func init() {} or var foo = InitFoo().

