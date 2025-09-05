[2784] 05 Sep 07:36:32.356 # fork operation failed
[2784] 05 Sep 07:36:32.372 # Background saving terminated by signal 1
[2784] 05 Sep 07:36:38.061 * 10 changes in 300 seconds. Saving...
[2784] 05 Sep 07:36:38.064 * Background saving started by pid 2056


=== REDIS BUG REPORT START: Cut & paste starting from here ===
Redis version: 5.0.14.1
[2056] 05 Sep 07:36:38.155 # --- ABORT
[2056] 05 Sep 07:36:38.155 # --- STACK TRACE
redis-server.exe!StackTraceInfo((null):0)(0x00000016, 0x7FA72069DFC9, 0x1400DDD60, 0x1401B5750)
redis-server.exe!AbortHandler((null):0)(0x0014ED28, 0x1400F8FDF, 0x00000016, 0x1400DDD60)
redis-server.exe!raise(minkernel\crts\ucrt\src\appcrt\misc\signal.cpp:547)(0x0014ED01, 0x100000000, 0x00000000, 0x150DBF11)
redis-server.exe!abort(minkernel\crts\ucrt\src\appcrt\startup\abort.cpp:71)(0x150D0000, 0x1401A9160, 0x150DBF11, 0x0000005A)
redis-server.exe!zmalloc_default_oom(D:\dev\GitHub\redis\src\zmalloc.c:108)(0x00000000, 0x150DBF11, 0x0014F200, 0x0014F200)
redis-server.exe!zmalloc(D:\dev\GitHub\redis\src\zmalloc.c:119)(0x150DBF14, 0x7FA739C00009, 0x0014F200, 0x1BC00000)
redis-server.exe!rdbSaveLzfStringObject(D:\dev\GitHub\redis\src\rdb.c:363)(0x150DBF14, 0x7FA72069DFC9, 0x0014F200, 0x0014F200)
redis-server.exe!rdbSaveRawString(D:\dev\GitHub\redis\src\rdb.c:437)(0x000001F5, 0x00000000, 0x0059E360, 0x7FA6FD428620)
redis-server.exe!rdbSaveObject(D:\dev\GitHub\redis\src\rdb.c:789)(0x0014F128, 0x1993D552F00, 0x7FA700C00800, 0x0014F200)
redis-server.exe!rdbSaveKeyValuePair(D:\dev\GitHub\redis\src\rdb.c:1073)(0x0014F200, 0x00000000, 0x06000150, 0x00000009)
redis-server.exe!rdbSaveRio(D:\dev\GitHub\redis\src\rdb.c:1219)(0x0059E360, 0x00E70000, 0x00000000, 0x00000808)
redis-server.exe!rdbSave(D:\dev\GitHub\redis\src\rdb.c:1321)(0x000001F3, 0x00000190, 0x00E70000, 0x000001F3)
redis-server.exe!QForkChildInit(D:\dev\GitHub\redis\src\rdb.c:1321)(0x000001D4, 0x00000000, 0x000001D4, 0x2AAAAAAAAAAAAAAB)
redis-server.exe!main(D:\dev\GitHub\redis\src\rdb.c:1321)(0x00000000, 0x00000000, 0x004AA7F0, 0x00000000)
redis-server.exe!__scrt_common_main_seh(d:\a01\_work\12\s\src\vctools\crt\vcstartup\src\startup\exe_common.inl:288)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
KERNEL32.DLL!BaseThreadInitThunk(d:\a01\_work\12\s\src\vctools\crt\vcstartup\src\startup\exe_common.inl:288)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(d:\a01\_work\12\s\src\vctools\crt\vcstartup\src\startup\exe_common.inl:288)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
ntdll.dll!RtlUserThreadStart(d:\a01\_work\12\s\src\vctools\crt\vcstartup\src\startup\exe_common.inl:288)(0x00000000, 0x00000000, 0x00000000, 0x00000000)
[2056] 05 Sep 07:36:38.170 # 
=== REDIS BUG REPORT END. Make sure to include from START to END. ===