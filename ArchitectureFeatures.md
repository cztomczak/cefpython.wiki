# Architecture & Features #

Table of contents: 

## CEF 3 summary ##
  * supports html5 audio/video, good performance of webgl and other accelerated content
  * uses multi process architecture and [Chromium Content API](http://www.chromium.org/developers/content-module/content-api), thus giving performance and features similar to Chrome
  * V8 engine is runing in a separate process so javascript integration can be done only through asynchronous messaging between processes, in CEF 1 you can call javascript and python back synchronously
  * single process is for debugging purposes only, it is unstable, it will likely be fixed in the future as Chromium for mobile devices needs a stable single-process mode

CEF 3 comes with the the latest version of Chrome.


For more information on CEF architecture see this wiki page on the Chromium Embedded project:
https://bitbucket.org/chromiumembedded/cef/wiki/Architecture.md

## CEF 3 features ported in CEF Python 3 ##

  * [Frame](Frame) object
  * [Browser](Browser) object
  * [ApplicationSettings](ApplicationSettings)
  * [BrowserSettings](BrowserSettings)
  * [DownloadHandler](DownloadHandler)
  * [JavascriptBindings](JavascriptBindings)
  * [JavascriptCallback](JavascriptCallback)
  * Python callbacks
  * [JavascriptContextHandler](JavascriptContextHandler) (partially)
  * JavascriptDialogHandler
  * [RequestHandler](RequestHandler)
  * [Request](Request) object
  * [WebPluginInfo](WebPluginInfo)
  * [Cookie](Cookie)
  * [CookieManager](CookieManager)
  * [CookieVisitor](CookieVisitor)
  * [LoadHandler](LoadHandler)
  * [RenderHandler](RenderHandler)
  * [ResourceHandler](ResourceHandler)
  * [Response](Response) object
  * [WebRequest](WebRequest) and [WebRequestClient](WebRequestClient)
  * [LifespanHandler](LifespanHandler) (partially)

## CEF 3 features not yet ported to CEF Python 3 ##

  * [context menu handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_context_menu_handler.h) & [menu model](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_menu_model.h) - API is not provided, but context menu is configurable, see ApplicationSettings.`context_menu`
  * [dialog handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_dialog_handler.h)
  * [dom manipulation](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_dom.h) - won't be implemented as it was deprecated and has memory leaks. The recommended way is to manipulate DOM through javascript and report to python through javascript bindings.
  * [focus handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_focus_handler.h)
  * [geolocation](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_geolocation.h) & [geolocation handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_geolocation_handler.h)
  * [origin whitelist](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_origin_whitelist.h)
  * [proxy handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_proxy_handler.h)
  * [render process handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_render_process_handler.h)
  * [resource bundle handler](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_resource_bundle_handler.h)
  * [custom scheme](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_scheme.h)
  * [stream reader & writer](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_stream.h) for request response
  * [trace notifications](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_trace.h) & [trace event](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_trace_event.h)
  * [web plugin](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_web_plugin.h) (WebPluginInfo already implemented)
  * [xml reader](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_xml_reader.h)
  * [zip reader](https://bitbucket.org/chromiumembedded/cef/src/master/include/cef_zip_reader.h)

