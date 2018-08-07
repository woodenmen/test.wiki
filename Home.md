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