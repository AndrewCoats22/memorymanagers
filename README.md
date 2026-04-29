# Author: Andrew Coats
# Date: 11/29/25
# Purpose: Managed Memory with More Concurrency and Threads

# Part 1: sharedhash Report

The conversion of sharedhash was relatively smooth with the steps provided, atleast in terms
of implementation. In terms of troubleshooting and error handling though, it was a bit more
challenging as there were several different aspects to consider when making some changes. For 
example, during step 4, since we are no longer using mmap() and now rely on malloc(), we now
need to make sure all related use cases of malloc() have an associated free(), this caused me
to have a memory leak before I checked it with Valgrind.

In terms of final output is not much better. The regular single thread output works perfectly, but the multi process output claims to have too many files open, and the threaded output is running into
a segementation fault when running the 1MB file. The threaded output may be solved though in the next
step when it comes to optimization, as I tested smaller 1KB, 10KB, and 100KB files with the threaded
output and it worked well. I'm going to continue onto optimization and see how this will unfold more.

# *UPDATE* 12/3/2025 

I've continued working on this after submitting it and I figured out what was causing the error,
I was running out of memory in the 2 MB pool allocated for the program. So now to remedy it I introduced
batching and hard capped the number of concurrent threads to 50. The threaded output now processes 1MB files smoothly.

# Part 1: shared hash Outputs

    gcc -Wall -Wextra -o sharedhash sharedhash.c
    ./sharedhash test_1MB.bin : Final Signature: 822655468
    ./sharedhash test_1MB.bin -m : pipe: Too many open files
    ./sharedhash test_1MB.bin -t : Final Signature: 822655468

# Part 2: esharedhash Report

The implementation I chose was A, per-thread memory pools because it seemed relatively straight forward,
and since the lock was acting as a bottleneck, removing it and only using it as a fallback device seemed
appealing when trying to fully harness parallelism. The implementation of this was surprisingly simple,
especially when following the provided implementation sketch. I did need to adjust umalloc, but it does
not affect its functionality outside of the threaded output.

In terms of measured performance I was astonished but not surprised at just how much better this implementation
is in terms of power and speed. This makes me think that there is something wrong with my initial threaded implemenation
in sharedhash, but at the same time this could also just be the bottleneck severely hampering processing speed and 
making way too much overhead. Overall this was a very interesting project, if I had more time I would explore the
other options more, but I'm content with my choice for this project.

# *UPDATE* 12/3/2025 

Due to the fixes made in part 1, I will now also provide updated timing data below the original timing data.
It should be interesting to compare the old data with the new data post fix. Whats I found interesting is that
it appears that esharedhash actually lost efficiency from the change, which I would assume is due to the benefits
of per-thread memory pooling being dampered heavily by putting a cap on the maximum number of threads out at any
time.

# Part 2: esharedhash Timing Data
    (All of these tests were done using -t)
    (All testing pairs had the same final signature)

    1KB:
    -sharedhash:  real:0.005s, user:0, sys:0
    -esharedhash: real:0.005s, user:0, sys:0

    10KB:
    -sharedhash:  real:0.023s, user:0.016s, sys:0
    -esharedhash: real:0.007s, user:0, sys:0

    100KB:
    -sharedhash:  real:1.581s, user:1.531s, sys:0.391s
    -esharedhash: real:0.013s, user:0, sys:0.016s

    1MB:
    -sharedhash:  Segmentation Fault
    -esharedhash: real:0.086s, user:0.078, sys:0.109

# Part 2: esharedhash Timing Data POST-FIX
    (All of these tests were done using -t)
    (All testing pairs had the same final signature)

    1KB:
    -sharedhash:  real:0.014s, user:0, sys:0
    -esharedhash: real:0.005s, user:0, sys:0

    10KB:
    -sharedhash:  real:0.014s, user:0, sys:0
    -esharedhash: real:0.006s, user:0.016s, sys:0

    100KB:
    -sharedhash:  real:0.021s, user:0.016s, sys:0s
    -esharedhash: real:0.020s, user:0.016, sys:0s

    1MB:
    -sharedhash:  real:0.177s, user:0.172s, sys:0
    -esharedhash: real:0.162s, user:0.141s, sys:0.016s
