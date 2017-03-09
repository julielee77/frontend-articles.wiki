# REST及RESTful
## 什么是REST?
REST（REpresenstation State Tranfer）描述了一个架构样式的网格系统，比如web应用程序。**REST指的是一组架构约束条件和原则。**

Web程序最重要的REST原则是，客户端和服务器之间的交互在请求之间是无状态的。从客户端到服务器的每个请求都必须包含理解请求所必需的信息。如果服务器在请求之间的任何时间重启，客户端不会得到通知。此外，无状态请求可以由任何可用服务器回答，这个十分适合云计算之类的环境。客户端可以缓存数据以改进性能。

在服务器端，应用程序和功能可以分为各种资源。资源是一个有趣的概念实体，它向客户端公开。资源的例子有：应用程序对象、数据库记录、算法等等。每个资源都使用URI得到一个唯一的地址。所有资源都共享统一的界面，以便在客户端和服务器之间传输状态。使用的是标准的HTTP方法，比如GET、PUT、POST和DELETE。Hypermdia是应用程序状态引擎，资源表示通过超链接互联。

另一个重要的REST原则是分层系统，这表示组件无法了解它与之交互的中间层以外的组件。通过将系统知识限制在单个层，可以限制整个系统的复杂性，促进了底层的独立性。

当REST架构的约束条件作为一个整体应用时，将生成一个可以扩展到大客户端的应用程序。它还降低了客户端和服务器之间的交互延迟。统一界面简化了整个系统架构，改进了子系统之间交互的可见性。**REST简化了客户端和服务器的实现。**
## RESTful的实现
webService的三要素：

- SOAP（Simple Object Access Protocol）--描述传递信息的格式，如XML、JSON等
- WSDL（Web Service Descriptional Language）--描述如何访问具体的接口
- UDDI（Universal Description Discovery and Integration）--管理、分发、查询webService
    
最近，使用RPC（Remote Produce Call）样式架构构建的基于SOAP的Web服务成为实现SOA（Service-oriented Architecture）最常用的方法。PRC样式的Web服务客户端将成为一个装满数据的信封（包括方法和参数信息）通过HTTP发送到服务器。客户端收到响应并打开信封。每个对象都有自己独特的方法以及仅公开一个URI的RPC样式Web服务，URI表示单个端点。它忽略HTTP的大部分特性且仅支持POST方法。

由于轻量级以及通过HTTP直接传输数据的特性，Web服务的RESTful方法已经成为最常见的替代方法。可以使用各种语言（比如Java、Perl、Ruby、Python、PHP和Javascript[包括AJAX]）实现客户端。RESTful Web 服务通常可以通过自动化客户端或代表用户的应用程序访问。单时，这种服务的简便行让用户能够与之直接交互，使用他们的Web浏览构建一个GETURL并读取返回的内容。

在REST样式的Web服务中，每个资源都有一个地址。资源本身都是方法调用的目标，方法列表对所有资源都是一样的。这些方法都是标准方法，包括HTTP GET、POST、PUT、DELETE，还可能包括HEADER和OPTIONS。

在RPC样式的架构中，关注点在于方法，而在REST样式的架构中，关注点在于资源--将使用标准方法检索并操作信息片段（使用表示的形式）。资源表示形式在表示形式中使用超链接互联。

REST-RPC混合Web服务不适用信封包装法方法／参数和数据，而是直接通过HTTP传输数据，这与REST样式的Web服务时类似的，但是它不使用标准的HTTP方法操作资源。它在HTTP请求的URI部分存储请求信息。Yahoo和Flickr API和del.icio.us API 都使用这种混合架构。

