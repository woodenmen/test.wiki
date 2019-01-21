实时渲染的书籍
http://www.realtimerendering.com/books.html


adb forward tcp:9222 localabstract:chrome_devtools_remote

https://blog.csdn.net/luoshengyang/article/details/50450100

https://blog.csdn.net/luoshengyang/article/details/50414848

这两篇文章挺好的



=======================
chrome代码日志错误：
void RenderFrameHostImpl::OnDidFailLoadWithError(
    const GURL& url,
    int error_code,
    const base::string16& error_description) {
  TRACE_EVENT2("navigation",
               "RenderFrameHostImpl::### **OnDidFailProvisionalLoadWithError**",
               "frame_tree_node", frame_tree_node_->frame_tree_node_id(),
               "error", error_code);

测试网址：
http://www.atool.org/httptest.php
http://httpstat.us/
https://badssl.com/
http://savanttools.com/test-http-status-codes 
git cl format
揭秘chromium内部目录结构
https://blog.csdn.net/lihui130135/article/details/44956683
tcpdump -i wlan0 -w /sdcard/xxx.cap
adb logcat -c && adb logcat >d:\ss.log
============
/projects/m63_0702/chromium63$ addr2line -f -C -e out/Release/lib.unstripped/libchrome.so 002ef277
==================
chromium调试：
adb forward tcp:9222 localabstract:chrome_devtools_remote
chrome://inspect
http://localhost:9222/json
chrome-devtools://devtools/bundled/inspector.html?


用这个命令
adb shell rm -rf /data/log/android_logs && adb reboot && adb wait-for-device && adb shell sleep 30 && adb pull /data/log/android_logs .
抓里面的前30s开机日志
