Currently there are some exceptions when running you module/plugin directly through NetBeans. Till this problems are solved its not possible to start directly.

<pre><code class="java">
INFO [org.netbeans.TopSecurityManager]
java.lang.Exception: Dangerous reflection access to sun.misc.Unsafe by class org.lwjgl.MemoryUtilSun$AccessorUnsafe detected!
[catch] at org.netbeans.TopSecurityManager.checkMemberAccess(TopSecurityManager.java:440)
	at java.lang.Class.checkMemberAccess(Class.java:2176)
	at java.lang.Class.getDeclaredFields(Class.java:1761)
	at org.lwjgl.MemoryUtilSun$AccessorUnsafe.getUnsafeInstance(MemoryUtilSun.java:74)
	at org.lwjgl.MemoryUtilSun$AccessorUnsafe.<init>(MemoryUtilSun.java:62)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:57)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:525)
	at java.lang.Class.newInstance0(Class.java:374)
	at java.lang.Class.newInstance(Class.java:327)
	at org.lwjgl.MemoryUtil.loadAccessor(MemoryUtil.java:375)
	at org.lwjgl.MemoryUtil.<clinit>(MemoryUtil.java:63)
	at org.lwjgl.opengl.GLContext.getFunctionAddress(GLContext.java:213)
	at org.lwjgl.opengl.ContextCapabilities.initAllStubs(ContextCapabilities.java:5280)
	at org.lwjgl.opengl.ContextCapabilities.<init>(ContextCapabilities.java:5686)
	at org.lwjgl.opengl.GLContext.useContext(GLContext.java:374)
	at org.lwjgl.opengl.ContextGL.makeCurrent(ContextGL.java:195)
	at org.lwjgl.opengl.DrawableGL.makeCurrent(DrawableGL.java:110)
	at org.lwjgl.opengl.Pbuffer.makeCurrent(Pbuffer.java:51)
	at com.jme3.system.lwjgl.LwjglOffscreenBuffer.initInThread(LwjglOffscreenBuffer.java:80)
	at com.jme3.system.lwjgl.LwjglOffscreenBuffer.run(LwjglOffscreenBuffer.java:149)
	at java.lang.Thread.run(Thread.java:722)

SEVERE [com.jme3.app.Application]: Uncaught exception thrown in Thread[LWJGL Renderer Thread,6,IDE Main]
java.lang.AssertionError
	at com.jme3.scene.Spatial.updateWorldLightList(Spatial.java:468)
	at com.jme3.scene.Spatial.updateGeometricState(Spatial.java:710)
	at mars.auv.BasicAUV$2.call(BasicAUV.java:2214)
	at mars.auv.BasicAUV$2.call(BasicAUV.java:2211)
	at com.jme3.app.AppTask.invoke(AppTask.java:142)
	at com.jme3.app.Application.runQueuedTasks(Application.java:583)
	at com.jme3.app.Application.update(Application.java:596)
	at com.jme3.app.SimpleApplication.update(SimpleApplication.java:231)
	at com.jme3.system.awt.AwtPanelsContext.updateInThread(AwtPanelsContext.java:188)
	at com.jme3.system.awt.AwtPanelsContext.access$100(AwtPanelsContext.java:44)
	at com.jme3.system.awt.AwtPanelsContext$AwtPanelsListener.update(AwtPanelsContext.java:68)
	at com.jme3.system.lwjgl.LwjglOffscreenBuffer.runLoop(LwjglOffscreenBuffer.java:125)
	at com.jme3.system.lwjgl.LwjglOffscreenBuffer.run(LwjglOffscreenBuffer.java:151)
[catch] at java.lang.Thread.run(Thread.java:722)
</code></pre>

From what i found out (https://netbeans.org/projects/platform/lists/dev/archive/2013-10/message/213) it is an assertion problem. One has to disable assertions (-J-da).
http://wiki.netbeans.org/DevFaqPlatformRuntimeProperties