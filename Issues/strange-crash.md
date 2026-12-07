---
title: Strange crash
kuraa-document-id: ph12rv4y
in-process: true
done: true
---

\-------------------------------------

Translated Report (Full Report Below)

\-------------------------------------

Process:             Kuraa \[58169\]

Path:                /Applications/Kuraa.app/Contents/MacOS/Kuraa

Identifier:          org.kuraa.desktop

Version:             0.23.2 (0.23.2)

Code Type:           ARM-64 (Native)

Role:                Foreground

Parent Process:      launchd \[1\]

Coalition:           org.kuraa.desktop \[8233\]

User ID:             501

Date/Time:           2026-12-06 17:55:55.2636 +0545

Launch Time:         2026-12-06 17:50:51.8326 +0545

Hardware Model:      Mac17,3

OS Version:          macOS 27.0.1 (26A434)

Release Type:        User

Crash Reporter Key:  158B428E-CD02-E548-A6EF-37346D037032

Incident Identifier: C47C277D-4AB6-4FC7-88C8-E835B4CE212B

Sleep/Wake UUID:       DBF7852E-659A-45B5-939F-8DF34098E991

Time Awake Since Boot: 160000 seconds

Time Since Wake:       6703 seconds

System Integrity Protection: enabled

Triggered by Thread: 0  main, Dispatch Queue: com.apple.main-thread

Exception Type:    EXC_CRASH (SIGABRT)

Exception Codes:   0x0000000000000000, 0x0000000000000000

Termination Reason:  Namespace SIGNAL, Code 6, Abort trap: 6

Terminating Process: Kuraa \[58169\]

Application Specific Information:

abort() called

Thread 0 Crashed:: main Dispatch queue: com.apple.main-thread

0   libsystem_kernel.dylib        	       0x1916ed650 \__pthread_kill + 8

1   libsystem_pthread.dylib       	       0x19172997c pthread_kill + 296

2   libsystem_c.dylib             	       0x19162c458 abort + 148

3   Kuraa                         	       0x100ff34b8 0x100b80000 + 4666552

4   Kuraa                         	       0x100fefca8 0x100b80000 + 4652200

5   Kuraa                         	       0x100ff3ab4 0x100b80000 + 4668084

6   Kuraa                         	       0x100fe8b68 0x100b80000 + 4623208

7   Kuraa                         	       0x100fefcb4 0x100b80000 + 4652212

8   Kuraa                         	       0x100ee0e4c 0x100b80000 + 3542604

9   Kuraa                         	       0x100efcc30 0x100b80000 + 3656752

10  Kuraa                         	       0x100efcbec 0x100b80000 + 3656684

11  Kuraa                         	       0x100efd094 0x100b80000 + 3657876

12  Kuraa                         	       0x100fdbeac 0x100b80000 + 4570796

13  Kuraa                         	       0x100fdc0ec 0x100b80000 + 4571372

14  Kuraa                         	       0x100fbf74c 0x100b80000 + 4454220

15  WebKit                        	       0x1bf1fd1a0 DownloadClient::decideDestinationWithSuggestedFilename(WebKit::DownloadProxy&, WebCore::ResourceResponse const&, WTF::String const&, WTF::CompletionHandler\<void (WebKit::AllowOverwrite, WTF::String)>&&) + 480

16  WebKit                        	       0x1bf9851bc WebKit::DownloadProxy::decideDestinationWithSuggestedFilename(WebCore::ResourceResponse const&, WTF::String&&, WTF::CompletionHandler\<void (WTF::String, WebKit::SandboxExtensionHandle, WebKit::AllowOverwrite, WebKit::UseDownloadPlaceholder, WTF::URL const&, WebKit::SandboxExtensionHandle, std::\__1::span\<unsigned char const, 18446744073709551615ul>, std::\__1::span\<unsigned char const, 18446744073709551615ul>)>&&) + 552

17  WebKit                        	       0x1bf0a7d24 WebKit::DownloadProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&) + 1436

18  WebKit                        	       0x1beb4cb64 IPC::MessageReceiverMap::dispatchMessage(IPC::Connection&, IPC::Decoder&) + 464

19  WebKit                        	       0x1beb49cd4 WebKit::NetworkProcessProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&) + 6912

20  WebKit                        	       0x1bff26cf0 IPC::Connection::dispatchMessage(WTF::UniqueRef\<IPC::Decoder>) + 364

21  WebKit                        	       0x1bff56d98 WTF::Detail::CallableWrapper\<IPC::Connection::enqueueIncomingMessage(WTF::UniqueRef\<IPC::Decoder>)::\$\_1, void>::call() + 132

22  JavaScriptCore                	       0x1b57035a0 WTF::RunLoop::performWork(void\*) + 336

23  CoreFoundation                	       0x1917ea944 \__CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION_\_ + 28

24  CoreFoundation                	       0x1917ea8d8 \__CFRunLoopDoSource0 + 224

25  CoreFoundation                	       0x1917ea610 \__CFRunLoopDoSources0 + 232

26  CoreFoundation                	       0x1917e91e0 \__CFRunLoopRun + 832

27  CoreFoundation                	       0x1918c382c \_CFRunLoopRunSpecificWithOptions + 536

28  HIToolbox                     	       0x19ec1c590 RunCurrentEventLoopInMode + 320

29  HIToolbox                     	       0x19ec1f91c ReceiveNextEventCommon + 492

30  HIToolbox                     	       0x19eda2380 \_BlockUntilNextEventMatchingListInMode + 48

31  AppKit                        	       0x1960e329c \_DPSBlockUntilNextEventMatchingListInMode + 292

32  AppKit                        	       0x195da04fc \_DPSNextEvent + 580

33  AppKit                        	       0x196618748 -\[NSApplication(NSEventRouting) \_nextEventMatchingEventMask:untilDate:inMode:dequeue:\] + 780

34  AppKit                        	       0x19661826c -\[NSApplication(NSEventRouting) nextEventMatchingMask:untilDate:inMode:dequeue:\] + 292

35  AppKit                        	       0x195fcbda8 -\[NSApplication \_doModalLoop:peek:\] + 216

36  AppKit                        	       0x195fcaa24 \__35-\[NSApplication runModalForWindow:\]\_block_invoke_2 + 56

37  AppKit                        	       0x195fca9d0 \__35-\[NSApplication runModalForWindow:\]\_block_invoke + 108

38  AppKit                        	       0x195fca280 \_NSTryRunModal + 100

39  AppKit                        	       0x195fca15c -\[NSApplication runModalForWindow:\] + 276

40  AppKit                        	       0x1969caebc -\[NSSavePanel runModal\] + 288

41  Kuraa                         	       0x100de5fec 0x100b80000 + 2514924

42  Kuraa                         	       0x100e7c1dc 0x100b80000 + 3129820

43  Kuraa                         	       0x100d2a6d4 0x100b80000 + 1746644

44  Kuraa                         	       0x100d59b24 0x100b80000 + 1940260

45  Kuraa                         	       0x100bfe04c 0x100b80000 + 516172

46  Kuraa                         	       0x100fbf564 0x100b80000 + 4453732

47  WebKit                        	       0x1bf1fd1a0 DownloadClient::decideDestinationWithSuggestedFilename(WebKit::DownloadProxy&, WebCore::ResourceResponse const&, WTF::String const&, WTF::CompletionHandler\<void (WebKit::AllowOverwrite, WTF::String)>&&) + 480

48  WebKit                        	       0x1bf9851bc WebKit::DownloadProxy::decideDestinationWithSuggestedFilename(WebCore::ResourceResponse const&, WTF::String&&, WTF::CompletionHandler\<void (WTF::String, WebKit::SandboxExtensionHandle, WebKit::AllowOverwrite, WebKit::UseDownloadPlaceholder, WTF::URL const&, WebKit::SandboxExtensionHandle, std::\__1::span\<unsigned char const, 18446744073709551615ul>, std::\__1::span\<unsigned char const, 18446744073709551615ul>)>&&) + 552

49  WebKit                        	       0x1bf0a7d24 WebKit::DownloadProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&) + 1436

50  WebKit                        	       0x1beb4cb64 IPC::MessageReceiverMap::dispatchMessage(IPC::Connection&, IPC::Decoder&) + 464

51  WebKit                        	       0x1beb49cd4 WebKit::NetworkProcessProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&) + 6912

52  WebKit                        	       0x1bff26cf0 IPC::Connection::dispatchMessage(WTF::UniqueRef\<IPC::Decoder>) + 364

53  WebKit                        	       0x1bff56d98 WTF::Detail::CallableWrapper\<IPC::Connection::enqueueIncomingMessage(WTF::UniqueRef\<IPC::Decoder>)::\$\_1, void>::call() + 132

54  JavaScriptCore                	       0x1b57035a0 WTF::RunLoop::performWork(void\*) + 336

55  CoreFoundation                	       0x1917ea944 \__CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION_\_ + 28

56  CoreFoundation                	       0x1917ea8d8 \__CFRunLoopDoSource0 + 224

57  CoreFoundation                	       0x1917ea610 \__CFRunLoopDoSources0 + 232

58  CoreFoundation                	       0x1917e91e0 \__CFRunLoopRun + 832

59  CoreFoundation                	       0x1918c382c \_CFRunLoopRunSpecificWithOptions + 536

60  HIToolbox                     	       0x19ec1c590 RunCurrentEventLoopInMode + 320

61  HIToolbox                     	       0x19ec1f91c ReceiveNextEventCommon + 492

62  HIToolbox                     	       0x19eda2380 \_BlockUntilNextEventMatchingListInMode + 48

63  AppKit                        	       0x1960e329c \_DPSBlockUntilNextEventMatchingListInMode + 292

64  AppKit                        	       0x195da04fc \_DPSNextEvent + 580

65  AppKit                        	       0x196618748 -\[NSApplication(NSEventRouting) \_nextEventMatchingEventMask:untilDate:inMode:dequeue:\] + 780

66  AppKit                        	       0x19661826c -\[NSApplication(NSEventRouting) nextEventMatchingMask:untilDate:inMode:dequeue:\] + 292

67  AppKit                        	       0x195d9390c -\[NSApplication run\] + 396

68  Kuraa                         	       0x100da0d94 0x100b80000 + 2231700

69  Kuraa                         	       0x100da663c 0x100b80000 + 2254396

70  Kuraa                         	       0x100daad20 0x100b80000 + 2272544

71  Kuraa                         	       0x100daacbc 0x100b80000 + 2272444

72  Kuraa                         	       0x100dc3180 0x100b80000 + 2371968

73  Kuraa                         	       0x100b813e0 0x100b80000 + 5088

74  Kuraa                         	       0x100b813cc 0x100b80000 + 5068

75  Kuraa                         	       0x100b81708 0x100b80000 + 5896

76  dyld                          	       0x191353e80 start + 6688

Thread 1:: com.apple.NSEventThread

0   libsystem_kernel.dylib        	       0x1916e4c20 mach_msg2_trap + 8

1   libsystem_kernel.dylib        	       0x1916f78e0 mach_msg2_internal + 76

2   libsystem_kernel.dylib        	       0x1916eda28 mach_msg_overwrite + 480

3   libsystem_kernel.dylib        	       0x1916e4fac mach_msg + 24

4   CoreFoundation                	       0x1917eaaec \__CFRunLoopServiceMachPort + 160

5   CoreFoundation                	       0x1917e9334 \__CFRunLoopRun + 1172

6   CoreFoundation                	       0x1918c382c \_CFRunLoopRunSpecificWithOptions + 536

7   AppKit                        	       0x195ec4844 \_NSEventThread + 184

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 2:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 3:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 4:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 5:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 6:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916eafcc kevent + 8

1   Kuraa                         	       0x100f8b7a0 0x100b80000 + 4241312

2   Kuraa                         	       0x100f8b488 0x100b80000 + 4240520

3   Kuraa                         	       0x100f8a6a4 0x100b80000 + 4236964

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 7:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 8:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 9:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 10:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 11:: tokio-rt-worker

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   Kuraa                         	       0x100f8b2bc 0x100b80000 + 4240060

3   Kuraa                         	       0x100f8a718 0x100b80000 + 4237080

4   Kuraa                         	       0x100f8d3c0 0x100b80000 + 4248512

5   Kuraa                         	       0x100f87d98 0x100b80000 + 4226456

6   Kuraa                         	       0x100f87adc 0x100b80000 + 4225756

7   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

8   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

9   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 12:: JavaScriptCore libpas scavenger

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1d0 \_pthread_cond_wait + 980

2   JavaScriptCore                	       0x1b5700b68 scavenger_thread_main + 788

3   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

4   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 13:: WebCore: Scrolling

0   libsystem_kernel.dylib        	       0x1916e4c20 mach_msg2_trap + 8

1   libsystem_kernel.dylib        	       0x1916f78e0 mach_msg2_internal + 76

2   libsystem_kernel.dylib        	       0x1916eda28 mach_msg_overwrite + 480

3   libsystem_kernel.dylib        	       0x1916e4fac mach_msg + 24

4   CoreFoundation                	       0x1917eaaec \__CFRunLoopServiceMachPort + 160

5   CoreFoundation                	       0x1917e9334 \__CFRunLoopRun + 1172

6   CoreFoundation                	       0x1918c382c \_CFRunLoopRunSpecificWithOptions + 536

7   CoreFoundation                	       0x1918614c4 CFRunLoopRun + 64

8   JavaScriptCore                	       0x1b62b7d40 WTF::Detail::CallableWrapper\<WTF::RunLoop::create(WTF::ASCIILiteral, WTF::ThreadType, WTF::ThreadQOS)::\$\_0, void>::call() + 136

9   JavaScriptCore                	       0x1b58252f8 WTF::Thread::entryPoint(WTF::Thread::NewThreadContext\*) + 152

10  JavaScriptCore                	       0x1b5825464 WTF::wtfThreadEntryPoint(void\*) + 16

11  libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

12  libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 14:

0   libsystem_kernel.dylib        	       0x1916e5910 read + 8

1   Kuraa                         	       0x100d2019c 0x100b80000 + 1704348

2   Kuraa                         	       0x100d20084 0x100b80000 + 1704068

3   Kuraa                         	       0x100efde8c 0x100b80000 + 3661452

4   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

5   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 15:: Log work queue

0   libsystem_kernel.dylib        	       0x1916e4b9c semaphore_wait_trap + 8

1   WebKit                        	       0x1bff5f434 WTF::Detail::CallableWrapper\<IPC::StreamConnectionWorkQueue::startProcessingThread()::\$\_0, void>::call() + 48

2   JavaScriptCore                	       0x1b58252f8 WTF::Thread::entryPoint(WTF::Thread::NewThreadContext\*) + 152

3   JavaScriptCore                	       0x1b5825464 WTF::wtfThreadEntryPoint(void\*) + 16

4   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

5   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 16:

Thread 17:

Thread 18:

Thread 19:: CVDisplayLink

0   libsystem_kernel.dylib        	       0x1916e850c \__psynch_cvwait + 8

1   libsystem_pthread.dylib       	       0x19172a1fc \_pthread_cond_wait + 1024

2   CoreVideo                     	       0x19c776ba4 CVDisplayLink::waitUntil(unsigned long long) + 332

3   CoreVideo                     	       0x19c775c88 CVDisplayLink::runIOThread() + 452

4   libsystem_pthread.dylib       	       0x191729d00 \_pthread_start + 136

5   libsystem_pthread.dylib       	       0x191724cec thread_start + 8

Thread 20:

Thread 0 crashed with ARM Thread State (64-bit):

x0: 0x0000000000000000   x1: 0x0000000000000000   x2: 0x0000000000000000   x3: 0x0000000000000000

x4: 0x0000000000000000   x5: 0x0000000000000002   x6: 0x000000000000000a   x7: 0xffffffffb00007ff

x8: 0x4a69c348d05c3b56   x9: 0x4a69c349277904d6  x10: 0x0000000000000002  x11: 0x00000000fffffffd

x12: 0x0000000000000000  x13: 0x0000000000000000  x14: 0x0000000000000000  x15: 0x0000000000000000

x16: 0x0000000000000148  x17: 0x00000001f8e8f518  x18: 0x0000000000000000  x19: 0x0000000000000006

x20: 0x0000000000000103  x21: 0x00000001f7254060  x22: 0x0000000000000002  x23: 0x000000016f276600

x24: 0x00000001011a6848  x25: 0x00000001011ae0f8  x26: 0x000000000000004b  x27: 0x000000011e17c340

x28: 0x0000000000000f03   fp: 0x000000016f276470   lr: 0x000000019172997c

sp: 0x000000016f276450   pc: 0x00000001916ed650 cpsr: 0x40000000

far: 0x0000000000000000  esr: 0x56000080 (Syscall)

Binary Images:

0x100b80000 -        0x101163fff org.kuraa.desktop (0.23.2) \<fa87ba88-75bb-3284-9795-21c719a8a52c> /Applications/Kuraa.app/Contents/MacOS/Kuraa

0x112380000 -        0x11238bfff libobjc-trampolines.dylib (\*) \<9ef9e491-f3d3-322c-918a-559d3b858d9a> /usr/lib/libobjc-trampolines.dylib

0x115270000 -        0x115273fff com.apple.AnnotationKit.axbundle (1.0) \<152ac869-b3c2-3f3c-a163-2f8e6b15bbb3> /System/Library/Accessibility/BundlesBase/com.apple.AnnotationKit.axbundle/Versions/A/com.apple.AnnotationKit

0x115284000 -        0x115287fff com.apple.WritingTools.axbundle (1.0) \<fd0462ea-50ad-3719-86bd-862b5dd8a866> /System/Library/Accessibility/BundlesBase/com.apple.WritingTools.axbundle/Versions/A/com.apple.WritingTools

0x115238000 -        0x11523bfff com.apple.AuthKitUI.axbundle (1.0) \<ca5ae068-7e27-3844-8546-4691d0ab8646> /System/Library/Accessibility/BundlesBase/com.apple.AuthKitUI.axbundle/Versions/A/com.apple.AuthKitUI

0x115250000 -        0x115253fff com.apple.imageKit.axbundle (1.0) \<06fdf068-8b35-39d2-9ca1-e2783be04a28> /System/Library/Accessibility/BundlesBase/com.apple.imageKit.axbundle/Versions/A/com.apple.imageKit

0x1152f4000 -        0x1152fbfff com.apple.AppKit.axbundle (1.0) \<c19eedc5-ea9b-3d4a-9707-971d6dbffca2> /System/Library/Accessibility/BundlesBase/com.apple.AppKit.axbundle/Versions/A/com.apple.AppKit

0x115298000 -        0x1152a3fff com.apple.Photos.axbundle (1.0) \<8f7b5dc3-22a4-39ec-b54f-b185e2950b54> /System/Library/Accessibility/BundlesBase/com.apple.Photos.axbundle/Versions/A/com.apple.Photos

0x115314000 -        0x115317fff com.apple.AOSUI.axbundle (1.0) \<ffb023f2-fa44-3b81-b206-79035f6bd6de> /System/Library/Accessibility/BundlesBase/com.apple.AOSUI.axbundle/Versions/A/com.apple.AOSUI

0x1152bc000 -        0x1152bffff com.apple.ContactsUI.axbundle (1.0) \<f5b61510-9158-30ef-aa7f-ec3369600d57> /System/Library/Accessibility/BundlesBase/com.apple.ContactsUI.axbundle/Versions/A/com.apple.ContactsUI

0x1152d0000 -        0x1152d3fff com.apple.securityinterface.axbundle (1.0) \<eeca670c-fff4-307c-8e29-a4b09667a814> /System/Library/Accessibility/BundlesBase/com.apple.securityinterface.axbundle/Versions/A/com.apple.securityinterface

0x115390000 -        0x11539bfff com.apple.VisionKitCore.axbundle (1.0) \<889a69bb-b7ae-3810-bc55-4bbdc437d9d5> /System/Library/Accessibility/BundlesBase/com.apple.VisionKitCore.axbundle/Versions/A/com.apple.VisionKitCore

0x1153b4000 -        0x1153bbfff com.apple.MapKit.axbundle (1.0) \<c04f1595-16a8-3ca7-bab0-78bca9f37b15> /System/Library/Accessibility/BundlesBase/com.apple.MapKit.axbundle/Versions/A/com.apple.MapKit

0x1153d0000 -        0x1153d7fff com.apple.AddressBook.framework.axbundle (1.0) \<dcfe142b-9c4c-3eb6-bbbb-4040ece01e4d> /System/Library/Accessibility/BundlesBase/com.apple.AddressBook.framework.axbundle/Versions/A/com.apple.AddressBook.framework

0x115360000 -        0x115363fff com.apple.LinkPresentation.axbundle (1.0) \<bc5e939f-0f6b-3989-8f10-0c14ef7899b3> /System/Library/Accessibility/BundlesBase/com.apple.LinkPresentation.axbundle/Versions/A/com.apple.LinkPresentation

0x115374000 -        0x115377fff com.apple.ToneKit.axbundle (1.0) \<b8a44a54-11ef-3ff8-8956-d1459dc0a23a> /System/Library/Accessibility/BundlesBase/com.apple.ToneKit.axbundle/Versions/A/com.apple.ToneKit

0x1153f0000 -        0x1153f3fff com.apple.OnBoardingKit.axbundle (1.0) \<37d625be-f86c-33a2-badc-580ec8b3aad5> /System/Library/Accessibility/BundlesBase/com.apple.OnBoardingKit.axbundle/Versions/A/com.apple.OnBoardingKit

0x115404000 -        0x115407fff com.apple.frameworks.preferencepanessupport.axbundle (1.0) \<6a60e4f1-2f39-3b21-abfb-0bcd65398df5> /System/Library/Accessibility/BundlesBase/com.apple.frameworks.preferencepanessupport.axbundle/Versions/A/com.apple.frameworks.preferencepanessupport

0x115418000 -        0x11541bfff com.apple.TextInputUIMac.axbundle (1.0) \<e0777ec6-c903-3551-b2b2-7e5f96e89e6b> /System/Library/Accessibility/BundlesBase/com.apple.TextInputUIMac.axbundle/Versions/A/com.apple.TextInputUIMac

0x11542c000 -        0x11542ffff com.apple.SharedWithYou.axbundle (1.0) \<af13c3b1-0853-3e96-af1f-f8b893125343> /System/Library/Accessibility/BundlesBase/com.apple.SharedWithYou.axbundle/Versions/A/com.apple.SharedWithYou

0x115328000 -        0x115337fff com.apple.PhotosUICore.axbundle (1.0) \<67b21e43-e811-3abf-b8ee-258d15d31bfc> /System/Library/Accessibility/BundlesBase/com.apple.PhotosUICore.axbundle/Versions/A/com.apple.PhotosUICore

0x115478000 -        0x11547bfff com.apple.CharacterPicker.axbundle (1.0) \<80aa2ae3-d8f3-3d9e-9a87-e28c170664b4> /System/Library/Accessibility/BundlesBase/com.apple.CharacterPicker.axbundle/Versions/A/com.apple.CharacterPicker

0x11548c000 -        0x11548ffff com.apple.ShareKit.axbundle (1.0) \<42cd9563-1db1-32a9-a2e6-59e29ed3324d> /System/Library/Accessibility/BundlesBase/com.apple.ShareKit.axbundle/Versions/A/com.apple.ShareKit

0x1154a0000 -        0x1154a3fff com.apple.SocialLayer.axbundle (1.0) \<3d1b17f9-e961-3507-a472-ffdba4d5ce18> /System/Library/Accessibility/BundlesBase/com.apple.SocialLayer.axbundle/Versions/A/com.apple.SocialLayer

0x121858000 -        0x1218bbfff com.apple.AppleMetalOpenGLRenderer (1.0) \<140d0cef-f342-380f-b7e7-cad89a979ec2> /System/Library/Extensions/AppleMetalOpenGLRenderer.bundle/Contents/MacOS/AppleMetalOpenGLRenderer

0x1916e4000 -        0x1917229ab libsystem_kernel.dylib (\*) \<f63bf418-8f75-34a4-aaf1-8caf2b9b6a05> /usr/lib/system/libsystem_kernel.dylib

0x191723000 -        0x19172f91b libsystem_pthread.dylib (\*) \<5a1828c3-cbc2-3b85-bd07-c8ed10021a41> /usr/lib/system/libsystem_pthread.dylib

0x1915b1000 -        0x191633ca3 libsystem_c.dylib (\*) \<fba7b23e-aa60-3a90-9aa4-a7a2e0ad63ee> /usr/lib/system/libsystem_c.dylib

0x1beb0b000 -        0x1c03ac48b com.apple.WebKit (22625) \<70bee322-37ee-3b22-8012-4f76ba105c29> /System/Library/Frameworks/WebKit.framework/Versions/A/WebKit

0x1b56ed000 -        0x1b7d52f37 com.apple.JavaScriptCore (22625) \<798e8d5d-b1a1-3ab1-89c7-8329cb6c0d15> /System/Library/Frameworks/JavaScriptCore.framework/Versions/A/JavaScriptCore

0x191769000 -        0x191bf9e9f com.apple.CoreFoundation (6.9) \<727e905e-f344-3823-8e13-e7a096388321> /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

0x19eb61000 -        0x19ee454ff com.apple.HIToolbox (2.1.1) \<5d739a34-36b7-39b9-ba3b-7608b59c07a8> /System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/HIToolbox.framework/Versions/A/HIToolbox

0x195d67000 -        0x1973a950b com.apple.AppKit (6.9) \<2688afbc-5c39-3132-bcf5-8d00d32d7615> /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

0x191322000 -        0x1913e16e3 dyld (\*) \<d341ddcb-7969-3a9c-8e03-0cf4751398a9> /usr/lib/dyld

0x0 - 0xffffffffffffffff ??? (\*) \<00000000-0000-0000-0000-000000000000> ???

0x19c773000 -        0x19c817bc3 com.apple.CoreVideo (1.8) \<2dd9bdac-2339-34e3-b1d4-3c6680f85485> /System/Library/Frameworks/CoreVideo.framework/Versions/A/CoreVideo

External Modification Summary:

Calls made by other processes targeting this process:

task_for_pid: 0

thread_create: 0

thread_set_state: 0

Calls made by this process:

task_for_pid: 0

thread_create: 0

thread_set_state: 0

Calls made by all processes on this machine:

task_for_pid: 0

thread_create: 0

thread_set_state: 0

VM Region Summary:

ReadOnly portion of Libraries: Total=3.1G resident=0K(0%) swapped_out_or_unallocated=3.1G(100%)

Writable regions: Total=4.5G written=1041K(0%) resident=849K(0%) swapped_out=192K(0%) unallocated=4.5G(100%)

VIRTUAL   REGION 

REGION TYPE                        SIZE    COUNT (non-coalesced) 

===========                     =======  ======= 

Accelerate Framework               256K        2 

Activity Tracing                   256K        1 

AttributeGraph Data               1024K        1 

CG Image                           608K        4 

ColorSync                           32K        2 

CoreAnimation                     1456K       82 

CoreGraphics                        48K        3 

CoreUI Image Data                 1248K        7 

Deferred Reclaim                  64.0M        1 

Foundation                         144K        3 

Guard                            385.0G        1 

Image IO                            32K        2 

JS VM Reservations (reserved)      4.0G        1         reserved VM address space (unallocated)

Malloc                           362.2M       48 

Malloc Guard Page                 3664K        4 

OS Alloc Once                       48K        2 

SQLite Page Cache                  128K        1 

Stack                             35.1M       22 

Stack Guard                       56.3M       21 

Untagged                          1872K       29 

Untagged (reserved)               1536K       12         reserved VM address space (unallocated)

\__AUTH                            7462K      794 

\__AUTH_CONST                     110.4M     1173 

\__CTF                               824        1 

\__DATA                            49.0M     1203 

\__DATA_CONST                      39.2M     1205 

\__DATA_DIRTY                      17.4M     1051 

\__FONT_DATA                        2352        1 

\__GLSLBUILTINS                    5176K        1 

\__LINKEDIT                         1.6G       26 

\__OBJC_RO                        118.0M        1 

\__OBJC_RW                         2735K        1 

\__TEXT                             1.6G     1292 

\__TPRO_CONST                       132K        4 

mapped file                      319.3M       68 

page table in kernel               849K        1 

shared memory                     1472K       20 

===========                     =======  ======= 

TOTAL                            393.3G     7091 

TOTAL, minus reserved VM space   389.3G     7091 

\-----------

Full Report

\-----------

{"app_name":"Kuraa","timestamp":"2026-12-06 17:55:56.00 +0545","app_version":"0.23.2","slice_uuid":"fa87ba88-75bb-3284-9795-21c719a8a52c","build_version":"0.23.2","platform":1,"bundleID":"org.kuraa.desktop","share_with_app_devs":1,"is_first_party":0,"bug_type":"309","os_version":"macOS 27.0.1 (26A434)","roots_installed":0,"name":"Kuraa","incident_id":"C47C277D-4AB6-4FC7-88C8-E835B4CE212B"}

{

"uptime" : 160000,

"procRole" : "Foreground",

"version" : 2,

"userID" : 501,

"deployVersion" : 210,

"modelCode" : "Mac17,3",

"coalitionID" : 8233,

"osVersion" : {

"train" : "macOS 27.0.1",

"build" : "26A434",

"releaseType" : "User"

},

"captureTime" : "2026-12-06 17:55:55.2636 +0545",

"codeSigningMonitor" : 2,

"incident" : "C47C277D-4AB6-4FC7-88C8-E835B4CE212B",

"pid" : 58169,

"translated" : false,

"cpuType" : "ARM-64",

"procLaunch" : "2026-12-06 17:50:51.8326 +0545",

"procStartAbsTime" : 4054231705233,

"procExitAbsTime" : 4061512328154,

"procName" : "Kuraa",

"procPath" : "\\/Applications\\/Kuraa.app\\/Contents\\/MacOS\\/Kuraa",

"bundleInfo" : {"CFBundleShortVersionString":"0.23.2","CFBundleVersion":"0.23.2","CFBundleIdentifier":"org.kuraa.desktop"},

"storeInfo" : {"deviceIdentifierForVendor":"9D1DF19E-15A5-59C8-8095-64BDBFB65619","thirdParty":true},

"parentProc" : "launchd",

"parentPid" : 1,

"coalitionName" : "org.kuraa.desktop",

"crashReporterKey" : "158B428E-CD02-E548-A6EF-37346D037032",

"chargingStatus" : {"externalSourceConnected":true},

"developerMode" : 1,

"codeSigningID" : "org.kuraa.desktop",

"codeSigningTeamID" : "329R5JWLNS",

"codeSigningFlags" : 570503953,

"codeSigningValidationCategory" : 6,

"codeSigningTrustLevel" : 4294967295,

"codeSigningAuxiliaryInfo" : 0,

"instructionByteStream" : {"beforePC":"fyMD1f17v6n9AwCR69\\/\\/l78DAJH9e8Go\\/w9f1sADX9YQKYDSARAA1A==","atPC":"AwEAVH8jA9X9e7+p\\/QMAkeDf\\/5e\\/AwCR\\/XvBqP8PX9bAA1\\/WcAqA0g=="},

"bootSessionUUID" : "E354CDD5-A903-4B7D-A85F-AE6377928484",

"wakeTime" : 6703,

"sleepWakeUUID" : "DBF7852E-659A-45B5-939F-8DF34098E991",

"sip" : "enabled",

"exception" : {"codes":"0x0000000000000000, 0x0000000000000000","rawCodes":\[0,0\],"type":"EXC_CRASH","signal":"SIGABRT"},

"termination" : {"flags":0,"code":6,"namespace":"SIGNAL","indicator":"Abort trap: 6","byProc":"Kuraa","byPid":58169},

"asi" : {"libsystem_c.dylib":\["abort() called"\]},

"extMods" : {"caller":{"thread_create":0,"thread_set_state":0,"task_for_pid":0},"system":{"thread_create":0,"thread_set_state":0,"task_for_pid":0},"targeted":{"thread_create":0,"thread_set_state":0,"task_for_pid":0},"warnings":0},

"webkitMessageRingBuffer" : {"capacity":256,"currentIndex":76927,"ringBuffer":\[229,345,344,344,344,344,344,344,344,344,344,344,234,206,332,3135,1885,2934,332,3135,2191,3291,3291,397,332,222,234,208,214,2960,31,24,843,3192,1887,1886,1885,346,3855,3636,2191,3291,3291,3456,3456,3192,4428,4428,2920,2987,1887,1886,1885,2191,1887,3291,3291,360,389,403,404,3179,422,3133,429,426,425,366,3014,3133,360,389,403,404,422,3179,3133,3135,3110,332,3192,1887,1886,429,3291,3291,426,425,366,3014,3133,217,225,226,230,228,229,345,344,344,344,344,344,344,344,344,344,344,234,206,332,3135,2934,1885,332,3135,2191,397,332,222,234,208,214,2960,31,843,24,1887,1886,1885,1887,3192,1887,1886,1885,1887,3192,1887,1886,1885,3456,3117,3055,3456,3192,2987,1887,1886,1885,1887,3456,3117,3055,3192,2987,1887,1886,1885,3456,3192,1887,1886,1885,2987,1887,2987,2984,3456,2987,3192,1887,1886,1885,3456,2987,1887,2987,3247,2987,2987,2987,2987,3456,360,389,403,404,3179,3133,422,2987,3456,3192,1887,1886,1885,429,426,425,366,3014,3133,360,389,403,404,3179,422,3133,429,426,425,366,3014,3133,360,389,403,404,422,3179,3133,360,389,403,404,422,429,426,425,366,360,389,403,404,422,429,426,425,366,429,3014,3133,426,425,366,3135,332,3192,1887,1886,217,225,226,230,228\],"elementSize":2,"version":0},

"faultingThread" : 0,

"threads" : \[{"threadState":{"x":\[{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":2},{"value":10},{"value":18446744072367376383},{"value":5362031548862053206},{"value":5362031550323557590},{"value":2},{"value":4294967293},{"value":0},{"value":0},{"value":0},{"value":0},{"value":328},{"value":8470983960},{"value":0},{"value":6},{"value":259},{"value":8441380960,"symbolLocation":224,"symbol":"\_main_thread"},{"value":2},{"value":6159820288},{"value":4313475144},{"value":4313506040},{"value":75},{"value":4799841088},{"value":3843}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735174012},"cpsr":{"value":1073741824},"fp":{"value":6159819888},"sp":{"value":6159819856},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734927440,"matchesCrashFrame":1},"far":{"value":0}},"id":2607237,"triggered":true,"name":"main","queue":"com.apple.main-thread","frames":\[{"imageOffset":38480,"symbol":"\__pthread_kill","symbolLocation":8,"imageIndex":25},{"imageOffset":27004,"symbol":"pthread_kill","symbolLocation":296,"imageIndex":26},{"imageOffset":504920,"symbol":"abort","symbolLocation":148,"imageIndex":27},{"imageOffset":4666552,"imageIndex":0},{"imageOffset":4652200,"imageIndex":0},{"imageOffset":4668084,"imageIndex":0},{"imageOffset":4623208,"imageIndex":0},{"imageOffset":4652212,"imageIndex":0},{"imageOffset":3542604,"imageIndex":0},{"imageOffset":3656752,"imageIndex":0},{"imageOffset":3656684,"imageIndex":0},{"imageOffset":3657876,"imageIndex":0},{"imageOffset":4570796,"imageIndex":0},{"imageOffset":4571372,"imageIndex":0},{"imageOffset":4454220,"imageIndex":0},{"imageOffset":7283104,"symbol":"DownloadClient::decideDestinationWithSuggestedFilename(WebKit::DownloadProxy&, WebCore::ResourceResponse const&, WTF::String const&, WTF::CompletionHandler\<void (WebKit::AllowOverwrite, WTF::String)>&&)","symbolLocation":480,"imageIndex":28},{"imageOffset":15180220,"symbol":"WebKit::DownloadProxy::decideDestinationWithSuggestedFilename(WebCore::ResourceResponse const&, WTF::String&&, WTF::CompletionHandler\<void (WTF::String, WebKit::SandboxExtensionHandle, WebKit::AllowOverwrite, WebKit::UseDownloadPlaceholder, WTF::URL const&, WebKit::SandboxExtensionHandle, std::\__1::span\<unsigned char const, 18446744073709551615ul>, std::\__1::span\<unsigned char const, 18446744073709551615ul>)>&&)","symbolLocation":552,"imageIndex":28},{"imageOffset":5885220,"symbol":"WebKit::DownloadProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":1436,"imageIndex":28},{"imageOffset":269156,"symbol":"IPC::MessageReceiverMap::dispatchMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":464,"imageIndex":28},{"imageOffset":257236,"symbol":"WebKit::NetworkProcessProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":6912,"imageIndex":28},{"imageOffset":21085424,"symbol":"IPC::Connection::dispatchMessage(WTF::UniqueRef\<IPC::Decoder>)","symbolLocation":364,"imageIndex":28},{"imageOffset":21282200,"symbol":"WTF::Detail::CallableWrapper\<IPC::Connection::enqueueIncomingMessage(WTF::UniqueRef\<IPC::Decoder>)::\$\_1, void>::call()","symbolLocation":132,"imageIndex":28},{"imageOffset":91552,"symbol":"WTF::RunLoop::performWork(void\*)","symbolLocation":336,"imageIndex":29},{"imageOffset":530756,"symbol":"\__CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION_\_","symbolLocation":28,"imageIndex":30},{"imageOffset":530648,"symbol":"\__CFRunLoopDoSource0","symbolLocation":224,"imageIndex":30},{"imageOffset":529936,"symbol":"\__CFRunLoopDoSources0","symbolLocation":232,"imageIndex":30},{"imageOffset":524768,"symbol":"\__CFRunLoopRun","symbolLocation":832,"imageIndex":30},{"imageOffset":1419308,"symbol":"\_CFRunLoopRunSpecificWithOptions","symbolLocation":536,"imageIndex":30},{"imageOffset":767376,"symbol":"RunCurrentEventLoopInMode","symbolLocation":320,"imageIndex":31},{"imageOffset":780572,"symbol":"ReceiveNextEventCommon","symbolLocation":492,"imageIndex":31},{"imageOffset":2364288,"symbol":"\_BlockUntilNextEventMatchingListInMode","symbolLocation":48,"imageIndex":31},{"imageOffset":3654300,"symbol":"\_DPSBlockUntilNextEventMatchingListInMode","symbolLocation":292,"imageIndex":32},{"imageOffset":234748,"symbol":"\_DPSNextEvent","symbolLocation":580,"imageIndex":32},{"imageOffset":9115464,"symbol":"-\[NSApplication(NSEventRouting) \_nextEventMatchingEventMask:untilDate:inMode:dequeue:\]","symbolLocation":780,"imageIndex":32},{"imageOffset":9114220,"symbol":"-\[NSApplication(NSEventRouting) nextEventMatchingMask:untilDate:inMode:dequeue:\]","symbolLocation":292,"imageIndex":32},{"imageOffset":2510248,"symbol":"-\[NSApplication \_doModalLoop:peek:\]","symbolLocation":216,"imageIndex":32},{"imageOffset":2505252,"symbol":"\__35-\[NSApplication runModalForWindow:\]\_block_invoke_2","symbolLocation":56,"imageIndex":32},{"imageOffset":2505168,"symbol":"\__35-\[NSApplication runModalForWindow:\]\_block_invoke","symbolLocation":108,"imageIndex":32},{"imageOffset":2503296,"symbol":"\_NSTryRunModal","symbolLocation":100,"imageIndex":32},{"imageOffset":2503004,"symbol":"-\[NSApplication runModalForWindow:\]","symbolLocation":276,"imageIndex":32},{"imageOffset":12992188,"symbol":"-\[NSSavePanel runModal\]","symbolLocation":288,"imageIndex":32},{"imageOffset":2514924,"imageIndex":0},{"imageOffset":3129820,"imageIndex":0},{"imageOffset":1746644,"imageIndex":0},{"imageOffset":1940260,"imageIndex":0},{"imageOffset":516172,"imageIndex":0},{"imageOffset":4453732,"imageIndex":0},{"imageOffset":7283104,"symbol":"DownloadClient::decideDestinationWithSuggestedFilename(WebKit::DownloadProxy&, WebCore::ResourceResponse const&, WTF::String const&, WTF::CompletionHandler\<void (WebKit::AllowOverwrite, WTF::String)>&&)","symbolLocation":480,"imageIndex":28},{"imageOffset":15180220,"symbol":"WebKit::DownloadProxy::decideDestinationWithSuggestedFilename(WebCore::ResourceResponse const&, WTF::String&&, WTF::CompletionHandler\<void (WTF::String, WebKit::SandboxExtensionHandle, WebKit::AllowOverwrite, WebKit::UseDownloadPlaceholder, WTF::URL const&, WebKit::SandboxExtensionHandle, std::\__1::span\<unsigned char const, 18446744073709551615ul>, std::\__1::span\<unsigned char const, 18446744073709551615ul>)>&&)","symbolLocation":552,"imageIndex":28},{"imageOffset":5885220,"symbol":"WebKit::DownloadProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":1436,"imageIndex":28},{"imageOffset":269156,"symbol":"IPC::MessageReceiverMap::dispatchMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":464,"imageIndex":28},{"imageOffset":257236,"symbol":"WebKit::NetworkProcessProxy::didReceiveMessage(IPC::Connection&, IPC::Decoder&)","symbolLocation":6912,"imageIndex":28},{"imageOffset":21085424,"symbol":"IPC::Connection::dispatchMessage(WTF::UniqueRef\<IPC::Decoder>)","symbolLocation":364,"imageIndex":28},{"imageOffset":21282200,"symbol":"WTF::Detail::CallableWrapper\<IPC::Connection::enqueueIncomingMessage(WTF::UniqueRef\<IPC::Decoder>)::\$\_1, void>::call()","symbolLocation":132,"imageIndex":28},{"imageOffset":91552,"symbol":"WTF::RunLoop::performWork(void\*)","symbolLocation":336,"imageIndex":29},{"imageOffset":530756,"symbol":"\__CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION_\_","symbolLocation":28,"imageIndex":30},{"imageOffset":530648,"symbol":"\__CFRunLoopDoSource0","symbolLocation":224,"imageIndex":30},{"imageOffset":529936,"symbol":"\__CFRunLoopDoSources0","symbolLocation":232,"imageIndex":30},{"imageOffset":524768,"symbol":"\__CFRunLoopRun","symbolLocation":832,"imageIndex":30},{"imageOffset":1419308,"symbol":"\_CFRunLoopRunSpecificWithOptions","symbolLocation":536,"imageIndex":30},{"imageOffset":767376,"symbol":"RunCurrentEventLoopInMode","symbolLocation":320,"imageIndex":31},{"imageOffset":780572,"symbol":"ReceiveNextEventCommon","symbolLocation":492,"imageIndex":31},{"imageOffset":2364288,"symbol":"\_BlockUntilNextEventMatchingListInMode","symbolLocation":48,"imageIndex":31},{"imageOffset":3654300,"symbol":"\_DPSBlockUntilNextEventMatchingListInMode","symbolLocation":292,"imageIndex":32},{"imageOffset":234748,"symbol":"\_DPSNextEvent","symbolLocation":580,"imageIndex":32},{"imageOffset":9115464,"symbol":"-\[NSApplication(NSEventRouting) \_nextEventMatchingEventMask:untilDate:inMode:dequeue:\]","symbolLocation":780,"imageIndex":32},{"imageOffset":9114220,"symbol":"-\[NSApplication(NSEventRouting) nextEventMatchingMask:untilDate:inMode:dequeue:\]","symbolLocation":292,"imageIndex":32},{"imageOffset":182540,"symbol":"-\[NSApplication run\]","symbolLocation":396,"imageIndex":32},{"imageOffset":2231700,"imageIndex":0},{"imageOffset":2254396,"imageIndex":0},{"imageOffset":2272544,"imageIndex":0},{"imageOffset":2272444,"imageIndex":0},{"imageOffset":2371968,"imageIndex":0},{"imageOffset":5088,"imageIndex":0},{"imageOffset":5068,"imageIndex":0},{"imageOffset":5896,"imageIndex":0},{"imageOffset":204416,"symbol":"start","symbolLocation":6688,"imageIndex":33}\]},{"id":2607253,"name":"com.apple.NSEventThread","threadState":{"x":\[{"value":268451845},{"value":21592279046},{"value":8589934592},{"value":133053791862784},{"value":0},{"value":133053791862784},{"value":2},{"value":4294967295},{"value":0},{"value":17179869184},{"value":0},{"value":2},{"value":0},{"value":0},{"value":30979},{"value":0},{"value":18446744073709551569},{"value":8470985752},{"value":0},{"value":4294967295},{"value":2},{"value":133053791862784},{"value":0},{"value":133053791862784},{"value":21592279046},{"value":6162702488},{"value":8589934592},{"value":18446744073709550527},{"value":4412409862}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6734969056},"cpsr":{"value":0},"fp":{"value":6162702336},"sp":{"value":6162702256},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734892064},"far":{"value":0}},"frames":\[{"imageOffset":3104,"symbol":"mach_msg2_trap","symbolLocation":8,"imageIndex":25},{"imageOffset":80096,"symbol":"mach_msg2_internal","symbolLocation":76,"imageIndex":25},{"imageOffset":39464,"symbol":"mach_msg_overwrite","symbolLocation":480,"imageIndex":25},{"imageOffset":4012,"symbol":"mach_msg","symbolLocation":24,"imageIndex":25},{"imageOffset":531180,"symbol":"\__CFRunLoopServiceMachPort","symbolLocation":160,"imageIndex":30},{"imageOffset":525108,"symbol":"\__CFRunLoopRun","symbolLocation":1172,"imageIndex":30},{"imageOffset":1419308,"symbol":"\_CFRunLoopRunSpecificWithOptions","symbolLocation":536,"imageIndex":30},{"imageOffset":1431620,"symbol":"\_NSEventThread","symbolLocation":184,"imageIndex":32},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607254,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":2816},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6164851512},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338816},{"value":517133187136},{"value":6164852960},{"value":0},{"value":0},{"value":2816},{"value":3072},{"value":2817},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6164851632},"sp":{"value":6164851488},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607255,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6166997816},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338048},{"value":517133186848},{"value":6166999264},{"value":0},{"value":0},{"value":0},{"value":256},{"value":1},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6166997936},"sp":{"value":6166997792},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607256,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":256},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6169144120},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118337600},{"value":517133186752},{"value":6169145568},{"value":0},{"value":0},{"value":256},{"value":512},{"value":257},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6169144240},"sp":{"value":6169144096},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607257,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":5120},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6171290424},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338560},{"value":517133187040},{"value":6171291872},{"value":0},{"value":0},{"value":5120},{"value":5376},{"value":5121},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6171290544},"sp":{"value":6171290400},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607258,"name":"tokio-rt-worker","threadState":{"x":\[{"value":4},{"value":0},{"value":0},{"value":517119393792},{"value":1024},{"value":6173436680},{"value":0},{"value":0},{"value":1},{"value":6173436680},{"value":0},{"value":2},{"value":164328609845619258},{"value":164311017659572770},{"value":534528},{"value":12},{"value":363},{"value":17592186044416},{"value":0},{"value":517135303640},{"value":241000000},{"value":14356},{"value":517135303640},{"value":517135473696},{"value":0},{"value":517135473712},{"value":517083362304},{"value":517121319848},{"value":18446744073709551615}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":4311267232},"cpsr":{"value":536870912},"fp":{"value":6173436784},"sp":{"value":6173436640},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734917580},"far":{"value":0}},"frames":\[{"imageOffset":28620,"symbol":"kevent","symbolLocation":8,"imageIndex":25},{"imageOffset":4241312,"imageIndex":0},{"imageOffset":4240520,"imageIndex":0},{"imageOffset":4236964,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607259,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6175583032},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338304},{"value":517133186944},{"value":6175584480},{"value":0},{"value":0},{"value":0},{"value":256},{"value":1},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6175583152},"sp":{"value":6175583008},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607260,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6177729336},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118337920},{"value":517133186800},{"value":6177730784},{"value":0},{"value":0},{"value":0},{"value":256},{"value":1},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6177729456},"sp":{"value":6177729312},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607261,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6179875640},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338176},{"value":517133186896},{"value":6179877088},{"value":0},{"value":0},{"value":0},{"value":256},{"value":1},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6179875760},"sp":{"value":6179875616},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607262,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":768},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6182021944},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118338432},{"value":517133186992},{"value":6182023392},{"value":0},{"value":0},{"value":768},{"value":1024},{"value":769},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6182022064},"sp":{"value":6182021920},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607263,"name":"tokio-rt-worker","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":160},{"value":0},{"value":0},{"value":6184168248},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118337472},{"value":517133186704},{"value":6184169696},{"value":0},{"value":0},{"value":0},{"value":256},{"value":1},{"value":2},{"value":127}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6184168368},"sp":{"value":6184168224},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":4240060,"imageIndex":0},{"imageOffset":4237080,"imageIndex":0},{"imageOffset":4248512,"imageIndex":0},{"imageOffset":4226456,"imageIndex":0},{"imageOffset":4225756,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607292,"name":"JavaScriptCore libpas scavenger","threadState":{"x":\[{"value":260},{"value":0},{"value":587776},{"value":0},{"value":0},{"value":160},{"value":0},{"value":99998880},{"value":6185315992},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":4653754432},{"value":4653754496},{"value":6185316576},{"value":99998880},{"value":0},{"value":587776},{"value":717312},{"value":717057},{"value":8444166660,"symbolLocation":0,"symbol":"pas_heap_lock"},{"value":8448884736,"symbolLocation":4717456,"symbol":"pas_mar_global_registry"}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176144},"cpsr":{"value":1610612736},"fp":{"value":6185316112},"sp":{"value":6185315968},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29136,"symbol":"\_pthread_cond_wait","symbolLocation":980,"imageIndex":26},{"imageOffset":80744,"symbol":"scavenger_thread_main","symbolLocation":788,"imageIndex":29},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607320,"name":"WebCore: Scrolling","threadState":{"x":\[{"value":268451845},{"value":21592279046},{"value":8589934592},{"value":347458559279104},{"value":0},{"value":347458559279104},{"value":2},{"value":4294967295},{"value":0},{"value":17179869184},{"value":0},{"value":2},{"value":0},{"value":0},{"value":80899},{"value":212205744210176},{"value":18446744073709551569},{"value":8470985752},{"value":0},{"value":4294967295},{"value":2},{"value":347458559279104},{"value":0},{"value":347458559279104},{"value":21592279046},{"value":6187606024},{"value":8589934592},{"value":18446744073709550527},{"value":4412409862}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6734969056},"cpsr":{"value":0},"fp":{"value":6187605872},"sp":{"value":6187605792},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734892064},"far":{"value":0}},"frames":\[{"imageOffset":3104,"symbol":"mach_msg2_trap","symbolLocation":8,"imageIndex":25},{"imageOffset":80096,"symbol":"mach_msg2_internal","symbolLocation":76,"imageIndex":25},{"imageOffset":39464,"symbol":"mach_msg_overwrite","symbolLocation":480,"imageIndex":25},{"imageOffset":4012,"symbol":"mach_msg","symbolLocation":24,"imageIndex":25},{"imageOffset":531180,"symbol":"\__CFRunLoopServiceMachPort","symbolLocation":160,"imageIndex":30},{"imageOffset":525108,"symbol":"\__CFRunLoopRun","symbolLocation":1172,"imageIndex":30},{"imageOffset":1419308,"symbol":"\_CFRunLoopRunSpecificWithOptions","symbolLocation":536,"imageIndex":30},{"imageOffset":1017028,"symbol":"CFRunLoopRun","symbolLocation":64,"imageIndex":30},{"imageOffset":12365120,"symbol":"WTF::Detail::CallableWrapper\<WTF::RunLoop::create(WTF::ASCIILiteral, WTF::ThreadType, WTF::ThreadQOS)::\$\_0, void>::call()","symbolLocation":136,"imageIndex":29},{"imageOffset":1278712,"symbol":"WTF::Thread::entryPoint(WTF::Thread::NewThreadContext\*)","symbolLocation":152,"imageIndex":29},{"imageOffset":1279076,"symbol":"WTF::wtfThreadEntryPoint(void\*)","symbolLocation":16,"imageIndex":29},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2607337,"frames":\[{"imageOffset":6416,"symbol":"read","symbolLocation":8,"imageIndex":25},{"imageOffset":1704348,"imageIndex":0},{"imageOffset":1704068,"imageIndex":0},{"imageOffset":3661452,"imageIndex":0},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\],"threadState":{"x":\[{"value":4},{"value":0},{"value":8192},{"value":517083688320},{"value":728},{"value":256},{"value":10},{"value":18446744072367376383},{"value":1},{"value":4286385447},{"value":0},{"value":0},{"value":155233449664508632},{"value":155215857478461572},{"value":192512},{"value":21},{"value":3},{"value":17592186044416},{"value":0},{"value":4313534464},{"value":13},{"value":517112668160},{"value":0},{"value":517083688320},{"value":63},{"value":1},{"value":0},{"value":0},{"value":63}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":4308730268},"cpsr":{"value":1610612736},"fp":{"value":6189755600},"sp":{"value":6189751920},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734895376},"far":{"value":0}}},{"id":2607351,"name":"Log work queue","threadState":{"x":\[{"value":14},{"value":4798565504},{"value":24},{"value":6190897568},{"value":8408067432,"symbolLocation":0,"symbol":"\_os_log_current_test_callback"},{"value":3406124222148509700},{"value":0},{"value":4318102144},{"value":0},{"value":0},{"value":65},{"value":4871197164},{"value":1},{"value":1},{"value":0},{"value":0},{"value":18446744073709551580},{"value":8470988224},{"value":0},{"value":4798996096},{"value":4798996136},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":7515534388},"cpsr":{"value":2147483648},"fp":{"value":6190903168},"sp":{"value":6190903152},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734891932},"far":{"value":0}},"frames":\[{"imageOffset":2972,"symbol":"semaphore_wait_trap","symbolLocation":8,"imageIndex":25},{"imageOffset":21316660,"symbol":"WTF::Detail::CallableWrapper\<IPC::StreamConnectionWorkQueue::startProcessingThread()::\$\_0, void>::call()","symbolLocation":48,"imageIndex":28},{"imageOffset":1278712,"symbol":"WTF::Thread::entryPoint(WTF::Thread::NewThreadContext\*)","symbolLocation":152,"imageIndex":29},{"imageOffset":1279076,"symbol":"WTF::wtfThreadEntryPoint(void\*)","symbolLocation":16,"imageIndex":29},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2611794,"frames":\[\],"threadState":{"x":\[{"value":6190329856},{"value":170611},{"value":6189793280},{"value":0},{"value":409604},{"value":18446744073709551615},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":0},"cpsr":{"value":0},"fp":{"value":0},"sp":{"value":6190329856},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6735154392},"far":{"value":0}}},{"id":2612965,"frames":\[\],"threadState":{"x":\[{"value":6162132992},{"value":106707},{"value":6161596416},{"value":0},{"value":409604},{"value":18446744073709551615},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":0},"cpsr":{"value":0},"fp":{"value":0},"sp":{"value":6162132992},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6735154392},"far":{"value":0}}},{"id":2612968,"frames":\[\],"threadState":{"x":\[{"value":6191476736},{"value":100595},{"value":6190940160},{"value":0},{"value":409604},{"value":18446744073709551615},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":0},"cpsr":{"value":0},"fp":{"value":0},"sp":{"value":6191476736},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6735154392},"far":{"value":0}}},{"id":2613485,"name":"CVDisplayLink","threadState":{"x":\[{"value":260},{"value":0},{"value":0},{"value":0},{"value":0},{"value":65704},{"value":0},{"value":15657667},{"value":3899905},{"value":0},{"value":0},{"value":2},{"value":2},{"value":0},{"value":0},{"value":0},{"value":305},{"value":8470983888},{"value":0},{"value":517118512184},{"value":517118512248},{"value":1},{"value":15657667},{"value":0},{"value":0},{"value":3900160},{"value":3899905},{"value":6160412276},{"value":4061512375449}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":6735176188},"cpsr":{"value":2684354560},"fp":{"value":6160412080},"sp":{"value":6160411936},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6734906636},"far":{"value":0}},"frames":\[{"imageOffset":17676,"symbol":"\__psynch_cvwait","symbolLocation":8,"imageIndex":25},{"imageOffset":29180,"symbol":"\_pthread_cond_wait","symbolLocation":1024,"imageIndex":26},{"imageOffset":15268,"symbol":"CVDisplayLink::waitUntil(unsigned long long)","symbolLocation":332,"imageIndex":35},{"imageOffset":11400,"symbol":"CVDisplayLink::runIOThread()","symbolLocation":452,"imageIndex":35},{"imageOffset":27904,"symbol":"\_pthread_start","symbolLocation":136,"imageIndex":26},{"imageOffset":7404,"symbol":"thread_start","symbolLocation":8,"imageIndex":26}\]},{"id":2613502,"frames":\[\],"threadState":{"x":\[{"value":6160986112},{"value":108499},{"value":6160449536},{"value":0},{"value":409604},{"value":18446744073709551615},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0},{"value":0}\],"flavor":"ARM_THREAD_STATE64","lr":{"value":0},"cpsr":{"value":0},"fp":{"value":0},"sp":{"value":6160986112},"esr":{"value":1442840704,"description":"(Syscall)"},"pc":{"value":6735154392},"far":{"value":0}}}\],

"usedImages" : \[

{

"source" : "P",

"arch" : "arm64",

"base" : 4307025920,

"CFBundleShortVersionString" : "0.23.2",

"CFBundleIdentifier" : "org.kuraa.desktop",

"size" : 6176768,

"uuid" : "fa87ba88-75bb-3284-9795-21c719a8a52c",

"path" : "\\/Applications\\/Kuraa.app\\/Contents\\/MacOS\\/Kuraa",

"name" : "Kuraa",

"CFBundleVersion" : "0.23.2"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4600627200,

"size" : 49152,

"uuid" : "9ef9e491-f3d3-322c-918a-559d3b858d9a",

"path" : "\\/usr\\/lib\\/libobjc-trampolines.dylib",

"name" : "libobjc-trampolines.dylib"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4649844736,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AnnotationKit.axbundle",

"size" : 16384,

"uuid" : "152ac869-b3c2-3f3c-a163-2f8e6b15bbb3",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.AnnotationKit.axbundle\\/Versions\\/A\\/com.apple.AnnotationKit",

"name" : "com.apple.AnnotationKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4649926656,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.WritingTools.axbundle",

"size" : 16384,

"uuid" : "fd0462ea-50ad-3719-86bd-862b5dd8a866",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.WritingTools.axbundle\\/Versions\\/A\\/com.apple.WritingTools",

"name" : "com.apple.WritingTools",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4649615360,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AuthKitUI.axbundle",

"size" : 16384,

"uuid" : "ca5ae068-7e27-3844-8546-4691d0ab8646",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.AuthKitUI.axbundle\\/Versions\\/A\\/com.apple.AuthKitUI",

"name" : "com.apple.AuthKitUI",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4649713664,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.imageKit.axbundle",

"size" : 16384,

"uuid" : "06fdf068-8b35-39d2-9ca1-e2783be04a28",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.imageKit.axbundle\\/Versions\\/A\\/com.apple.imageKit",

"name" : "com.apple.imageKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650385408,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AppKit.axbundle",

"size" : 32768,

"uuid" : "c19eedc5-ea9b-3d4a-9707-971d6dbffca2",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.AppKit.axbundle\\/Versions\\/A\\/com.apple.AppKit",

"name" : "com.apple.AppKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650008576,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.Photos.axbundle",

"size" : 49152,

"uuid" : "8f7b5dc3-22a4-39ec-b54f-b185e2950b54",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.Photos.axbundle\\/Versions\\/A\\/com.apple.Photos",

"name" : "com.apple.Photos",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650516480,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AOSUI.axbundle",

"size" : 16384,

"uuid" : "ffb023f2-fa44-3b81-b206-79035f6bd6de",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.AOSUI.axbundle\\/Versions\\/A\\/com.apple.AOSUI",

"name" : "com.apple.AOSUI",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650156032,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.ContactsUI.axbundle",

"size" : 16384,

"uuid" : "f5b61510-9158-30ef-aa7f-ec3369600d57",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.ContactsUI.axbundle\\/Versions\\/A\\/com.apple.ContactsUI",

"name" : "com.apple.ContactsUI",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650237952,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.securityinterface.axbundle",

"size" : 16384,

"uuid" : "eeca670c-fff4-307c-8e29-a4b09667a814",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.securityinterface.axbundle\\/Versions\\/A\\/com.apple.securityinterface",

"name" : "com.apple.securityinterface",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651024384,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.VisionKitCore.axbundle",

"size" : 49152,

"uuid" : "889a69bb-b7ae-3810-bc55-4bbdc437d9d5",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.VisionKitCore.axbundle\\/Versions\\/A\\/com.apple.VisionKitCore",

"name" : "com.apple.VisionKitCore",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651171840,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.MapKit.axbundle",

"size" : 32768,

"uuid" : "c04f1595-16a8-3ca7-bab0-78bca9f37b15",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.MapKit.axbundle\\/Versions\\/A\\/com.apple.MapKit",

"name" : "com.apple.MapKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651286528,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AddressBook.framework.axbundle",

"size" : 32768,

"uuid" : "dcfe142b-9c4c-3eb6-bbbb-4040ece01e4d",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.AddressBook.framework.axbundle\\/Versions\\/A\\/com.apple.AddressBook.framework",

"name" : "com.apple.AddressBook.framework",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650827776,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.LinkPresentation.axbundle",

"size" : 16384,

"uuid" : "bc5e939f-0f6b-3989-8f10-0c14ef7899b3",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.LinkPresentation.axbundle\\/Versions\\/A\\/com.apple.LinkPresentation",

"name" : "com.apple.LinkPresentation",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650909696,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.ToneKit.axbundle",

"size" : 16384,

"uuid" : "b8a44a54-11ef-3ff8-8956-d1459dc0a23a",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.ToneKit.axbundle\\/Versions\\/A\\/com.apple.ToneKit",

"name" : "com.apple.ToneKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651417600,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.OnBoardingKit.axbundle",

"size" : 16384,

"uuid" : "37d625be-f86c-33a2-badc-580ec8b3aad5",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.OnBoardingKit.axbundle\\/Versions\\/A\\/com.apple.OnBoardingKit",

"name" : "com.apple.OnBoardingKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651499520,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.frameworks.preferencepanessupport.axbundle",

"size" : 16384,

"uuid" : "6a60e4f1-2f39-3b21-abfb-0bcd65398df5",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.frameworks.preferencepanessupport.axbundle\\/Versions\\/A\\/com.apple.frameworks.preferencepanessupport",

"name" : "com.apple.frameworks.preferencepanessupport",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651581440,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.TextInputUIMac.axbundle",

"size" : 16384,

"uuid" : "e0777ec6-c903-3551-b2b2-7e5f96e89e6b",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.TextInputUIMac.axbundle\\/Versions\\/A\\/com.apple.TextInputUIMac",

"name" : "com.apple.TextInputUIMac",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651663360,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.SharedWithYou.axbundle",

"size" : 16384,

"uuid" : "af13c3b1-0853-3e96-af1f-f8b893125343",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.SharedWithYou.axbundle\\/Versions\\/A\\/com.apple.SharedWithYou",

"name" : "com.apple.SharedWithYou",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4650598400,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.PhotosUICore.axbundle",

"size" : 65536,

"uuid" : "67b21e43-e811-3abf-b8ee-258d15d31bfc",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.PhotosUICore.axbundle\\/Versions\\/A\\/com.apple.PhotosUICore",

"name" : "com.apple.PhotosUICore",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4651974656,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.CharacterPicker.axbundle",

"size" : 16384,

"uuid" : "80aa2ae3-d8f3-3d9e-9a87-e28c170664b4",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.CharacterPicker.axbundle\\/Versions\\/A\\/com.apple.CharacterPicker",

"name" : "com.apple.CharacterPicker",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4652056576,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.ShareKit.axbundle",

"size" : 16384,

"uuid" : "42cd9563-1db1-32a9-a2e6-59e29ed3324d",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.ShareKit.axbundle\\/Versions\\/A\\/com.apple.ShareKit",

"name" : "com.apple.ShareKit",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4652138496,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.SocialLayer.axbundle",

"size" : 16384,

"uuid" : "3d1b17f9-e961-3507-a472-ffdba4d5ce18",

"path" : "\\/System\\/Library\\/Accessibility\\/BundlesBase\\/com.apple.SocialLayer.axbundle\\/Versions\\/A\\/com.apple.SocialLayer",

"name" : "com.apple.SocialLayer",

"CFBundleVersion" : "306"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 4857364480,

"CFBundleShortVersionString" : "1.0",

"CFBundleIdentifier" : "com.apple.AppleMetalOpenGLRenderer",

"size" : 409600,

"uuid" : "140d0cef-f342-380f-b7e7-cad89a979ec2",

"path" : "\\/System\\/Library\\/Extensions\\/AppleMetalOpenGLRenderer.bundle\\/Contents\\/MacOS\\/AppleMetalOpenGLRenderer",

"name" : "AppleMetalOpenGLRenderer",

"CFBundleVersion" : "1"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6734888960,

"size" : 256428,

"uuid" : "f63bf418-8f75-34a4-aaf1-8caf2b9b6a05",

"path" : "\\/usr\\/lib\\/system\\/libsystem_kernel.dylib",

"name" : "libsystem_kernel.dylib"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6735147008,

"size" : 51484,

"uuid" : "5a1828c3-cbc2-3b85-bd07-c8ed10021a41",

"path" : "\\/usr\\/lib\\/system\\/libsystem_pthread.dylib",

"name" : "libsystem_pthread.dylib"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6733631488,

"size" : 535716,

"uuid" : "fba7b23e-aa60-3a90-9aa4-a7a2e0ad63ee",

"path" : "\\/usr\\/lib\\/system\\/libsystem_c.dylib",

"name" : "libsystem_c.dylib"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 7494217728,

"CFBundleShortVersionString" : "22625",

"CFBundleIdentifier" : "com.apple.WebKit",

"size" : 25826444,

"uuid" : "70bee322-37ee-3b22-8012-4f76ba105c29",

"path" : "\\/System\\/Library\\/Frameworks\\/WebKit.framework\\/Versions\\/A\\/WebKit",

"name" : "WebKit",

"CFBundleVersion" : "22625.1.29.11.28"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 7338905600,

"CFBundleShortVersionString" : "22625",

"CFBundleIdentifier" : "com.apple.JavaScriptCore",

"size" : 40263480,

"uuid" : "798e8d5d-b1a1-3ab1-89c7-8329cb6c0d15",

"path" : "\\/System\\/Library\\/Frameworks\\/JavaScriptCore.framework\\/Versions\\/A\\/JavaScriptCore",

"name" : "JavaScriptCore",

"CFBundleVersion" : "22625.1.29.11.28"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6735433728,

"CFBundleShortVersionString" : "6.9",

"CFBundleIdentifier" : "com.apple.CoreFoundation",

"size" : 4787872,

"uuid" : "727e905e-f344-3823-8e13-e7a096388321",

"path" : "\\/System\\/Library\\/Frameworks\\/CoreFoundation.framework\\/Versions\\/A\\/CoreFoundation",

"name" : "CoreFoundation",

"CFBundleVersion" : "5027.0.69"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6957699072,

"CFBundleShortVersionString" : "2.1.1",

"CFBundleIdentifier" : "com.apple.HIToolbox",

"size" : 3032320,

"uuid" : "5d739a34-36b7-39b9-ba3b-7608b59c07a8",

"path" : "\\/System\\/Library\\/Frameworks\\/Carbon.framework\\/Versions\\/A\\/Frameworks\\/HIToolbox.framework\\/Versions\\/A\\/HIToolbox",

"name" : "HIToolbox"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6808825856,

"CFBundleShortVersionString" : "6.9",

"CFBundleIdentifier" : "com.apple.AppKit",

"size" : 23340300,

"uuid" : "2688afbc-5c39-3132-bcf5-8d00d32d7615",

"path" : "\\/System\\/Library\\/Frameworks\\/AppKit.framework\\/Versions\\/C\\/AppKit",

"name" : "AppKit",

"CFBundleVersion" : "2775.10.103.1"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6730948608,

"size" : 784100,

"uuid" : "d341ddcb-7969-3a9c-8e03-0cf4751398a9",

"path" : "\\/usr\\/lib\\/dyld",

"name" : "dyld"

},

{

"size" : 0,

"source" : "A",

"base" : 0,

"uuid" : "00000000-0000-0000-0000-000000000000"

},

{

"source" : "P",

"arch" : "arm64e",

"base" : 6920024064,

"CFBundleShortVersionString" : "1.8",

"CFBundleIdentifier" : "com.apple.CoreVideo",

"size" : 674756,

"uuid" : "2dd9bdac-2339-34e3-b1d4-3c6680f85485",

"path" : "\\/System\\/Library\\/Frameworks\\/CoreVideo.framework\\/Versions\\/A\\/CoreVideo",

"name" : "CoreVideo",

"CFBundleVersion" : "758.27"

}

\],

"sharedCache" : {

"base" : 6726205440,

"size" : 7410368512,

"uuid" : "c284a291-b68b-3d0d-a1a0-3f866f87efdc"

},

"vmSummary" : "ReadOnly portion of Libraries: Total=3.1G resident=0K(0%) swapped_out_or_unallocated=3.1G(100%)\\nWritable regions: Total=4.5G written=1041K(0%) resident=849K(0%) swapped_out=192K(0%) unallocated=4.5G(100%)\\n\\n                                VIRTUAL   REGION \\nREGION TYPE                        SIZE    COUNT (non-coalesced) \\n===========                     =======  ======= \\nAccelerate Framework               256K        2 \\nActivity Tracing                   256K        1 \\nAttributeGraph Data               1024K        1 \\nCG Image                           608K        4 \\nColorSync                           32K        2 \\nCoreAnimation                     1456K       82 \\nCoreGraphics                        48K        3 \\nCoreUI Image Data                 1248K        7 \\nDeferred Reclaim                  64.0M        1 \\nFoundation                         144K        3 \\nGuard                            385.0G        1 \\nImage IO                            32K        2 \\nJS VM Reservations (reserved)      4.0G        1         reserved VM address space (unallocated)\\nMalloc                           362.2M       48 \\nMalloc Guard Page                 3664K        4 \\nOS Alloc Once                       48K        2 \\nSQLite Page Cache                  128K        1 \\nStack                             35.1M       22 \\nStack Guard                       56.3M       21 \\nUntagged                          1872K       29 \\nUntagged (reserved)               1536K       12         reserved VM address space (unallocated)\\n__AUTH                            7462K      794 \\n__AUTH_CONST                     110.4M     1173 \\n__CTF                               824        1 \\n__DATA                            49.0M     1203 \\n__DATA_CONST                      39.2M     1205 \\n__DATA_DIRTY                      17.4M     1051 \\n__FONT_DATA                        2352        1 \\n__GLSLBUILTINS                    5176K        1 \\n__LINKEDIT                         1.6G       26 \\n__OBJC_RO                        118.0M        1 \\n__OBJC_RW                         2735K        1 \\n__TEXT                             1.6G     1292 \\n__TPRO_CONST                       132K        4 \\nmapped file                      319.3M       68 \\npage table in kernel               849K        1 \\nshared memory                     1472K       20 \\n===========                     =======  ======= \\nTOTAL                            393.3G     7091 \\nTOTAL, minus reserved VM space   389.3G     7091 \\n",

"legacyInfo" : {

"threadTriggered" : {

"name" : "main",

"queue" : "com.apple.main-thread"

}

},

"logWritingSignature" : "b1bde36747310657abd36c81d66103b81a7ad917",

"bug_type" : "309",

"roots_installed" : 0,

"trmStatus" : 1,

"trialInfo" : {

"rollouts" : \[

{

"rolloutId" : "654119024fac9d2df9ecb124",

"factorPackIds" : \[

\],

"deploymentId" : 240000004

},

{

"rolloutId" : "64b21a7351cbb02ce3442e4e",

"factorPackIds" : \[

"6647f0f7b6a75d3dc32993e7"

\],

"deploymentId" : 240000042

}

\],

"experiments" : \[

\]

}

}

Model: Mac17,3, BootROM 20457.1.29, proc 10:4:0:6 processors, 16 GB, SMC 

Graphics: Apple M5, Apple M5, Built-In

Display: Color LCD, 2560 x 1664 Retina, Main, MirrorOff, Online

Memory Module: LPDDR5, Micron

AirPort: chip id: 0x11 api 1.2 firmware \[Rev 91.104.6 PrxB1 dF=0\] phy \[30.1.148.0\], core80211 \[343.104.8 N1_b \], Sep 18 2026 22:22:02 version XBS_BUILD_TAG GIT_DESCRIBE FWID chip id: 0x11 api 1.2 firmware \[Rev 91.104.6 PrxB1 dF=0\] phy \[30.1.148.0\], core80211 \[343.104.8 N1_b \]

IO80211_driverkit-1585.80 "IO80211_driverkit-1585.80" Sep 18 2026 22:02:52

AirPort: 

Bluetooth: Version (null), 0 services, 0 devices, 0 incoming serial ports

Network Service: Wi-Fi, AirPort, en0

Thunderbolt Bus: MacBook Air, Apple Inc.

Thunderbolt Bus: MacBook Air, Apple Inc.
