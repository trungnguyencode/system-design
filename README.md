# System Design

Chào mừng bạn đến với khóa học. Tôi hy vọng khóa học này mang lại trải nghiệm học tập tuyệt vời.

_Khóa học này cũng có trên [website](https://karanpratapsingh.com/courses/system-design) của tôi và dưới dạng ebook trên [leanpub](https://leanpub.com/systemdesign). Nếu thấy hữu ích, hãy để lại một ⭐ để động viên tôi nhé!_

# Mục lục

- **Bắt đầu**

  - [System design là gì?](#system-design-là-gì)

- **Chương I**

  - [IP](#ip)
  - [Mô hình OSI](#mô-hình-osi)
  - [TCP và UDP](#tcp-và-udp)
  - [Hệ thống tên miền (DNS)](#hệ-thống-tên-miền-dns)
  - [Load Balancing](#load-balancing)
  - [Clustering](#clustering)
  - [Caching](#caching)
  - [Content Delivery Network (CDN)](#content-delivery-network-cdn)
  - [Proxy](#proxy)
  - [Availability](#availability)
  - [Scalability](#scalability)
  - [Storage](#storage)

- **Chương II**

  - [Databases và DBMS](#databases-và-dbms)
  - [SQL databases](#sql-databases)
  - [NoSQL databases](#nosql-databases)
  - [SQL vs NoSQL databases](#sql-vs-nosql-databases)
  - [Database Replication](#database-replication)
  - [Indexes](#indexes)
  - [Normalization và Denormalization](#normalization-và-denormalization)
  - [Mô hình nhất quán ACID và BASE](#mô-hình-nhất-quán-acid-và-base)
  - [CAP theorem](#cap-theorem)
  - [PACELC Theorem](#pacelc-theorem)
  - [Transactions](#transactions)
  - [Distributed Transactions](#distributed-transactions)
  - [Sharding](#sharding)
  - [Consistent Hashing](#consistent-hashing)
  - [Database Federation](#database-federation)

- **Chương III**

  - [N-tier architecture](#n-tier-architecture)
  - [Message Brokers](#message-brokers)
  - [Message Queues](#message-queues)
  - [Publish-Subscribe](#publish-subscribe)
  - [Enterprise Service Bus (ESB)](#enterprise-service-bus-esb)
  - [Monoliths và Microservices](#monoliths-và-microservices)
  - [Event-Driven Architecture (EDA)](#event-driven-architecture-eda)
  - [Event Sourcing](#event-sourcing)
  - [Command and Query Responsibility Segregation (CQRS)](#command-and-query-responsibility-segregation-cqrs)
  - [API Gateway](#api-gateway)
  - [REST, GraphQL, gRPC](#rest-graphql-grpc)
  - [Long polling, WebSockets, Server-Sent Events (SSE)](#long-polling-websockets-server-sent-events-sse)

- **Chương IV**

  - [Geohashing và Quadtrees](#geohashing-và-quadtrees)
  - [Circuit breaker](#circuit-breaker)
  - [Rate Limiting](#rate-limiting)
  - [Idempotency](#idempotency)
  - [Service Discovery](#service-discovery)
  - [SLA, SLO, SLI](#sla-slo-sli)
  - [Disaster recovery](#disaster-recovery)
  - [Virtual Machines (VMs) và Containers](#virtual-machines-vms-và-containers)
  - [OAuth 2.0 và OpenID Connect (OIDC)](#oauth-20-và-openid-connect-oidc)
  - [Single Sign-On (SSO)](#single-sign-on-sso)
  - [SSL, TLS, mTLS](#ssl-tls-mtls)

- **Chương V**

  - [System Design Interviews](#system-design-interviews)
  - [URL Shortener](#url-shortener)
  - [WhatsApp](#whatsapp)
  - [Twitter](#twitter)
  - [Netflix](#netflix)
  - [Uber](#uber)

- **Phụ lục**

  - [Bước tiếp theo](#bước-tiếp-theo)
  - [Tài liệu tham khảo](#tài-liệu-tham-khảo)

# System design là gì?

Trước khi bắt đầu khóa học, hãy cùng tìm hiểu xem system design thực sự là gì.

System design là quá trình xác định kiến trúc, giao diện và dữ liệu của một hệ thống đáp ứng các yêu cầu cụ thể. System design đáp ứng nhu cầu của doanh nghiệp hoặc tổ chức thông qua các hệ thống mạch lạc và hiệu quả. Nó đòi hỏi một cách tiếp cận có hệ thống để xây dựng và kỹ thuật hóa các hệ thống. Một thiết kế hệ thống tốt buộc chúng ta phải cân nhắc mọi thứ, từ hạ tầng cho đến dữ liệu và cách dữ liệu được lưu trữ.

## Tại sao System Design lại quan trọng?

System design giúp chúng ta định ra giải pháp đáp ứng các yêu cầu nghiệp vụ. Đây là một trong những quyết định sớm nhất mà ta có thể đưa ra khi xây dựng hệ thống. Thông thường, cần suy nghĩ ở mức cao vì những quyết định này rất khó sửa về sau. Nó cũng giúp dễ dàng lập luận và quản lý các thay đổi kiến trúc khi hệ thống phát triển.

# IP

Địa chỉ IP là một địa chỉ duy nhất để nhận diện một thiết bị trên internet hoặc mạng cục bộ. IP là viết tắt của _"Internet Protocol"_, tức là tập hợp các quy tắc quy định định dạng của dữ liệu được gửi qua internet hoặc mạng cục bộ.

Về bản chất, địa chỉ IP là định danh cho phép thông tin được gửi giữa các thiết bị trong mạng. Chúng chứa thông tin vị trí và giúp thiết bị có thể được truy cập để giao tiếp. Internet cần một cách để phân biệt các máy tính, router và website khác nhau. Địa chỉ IP cung cấp cách làm điều đó và là một phần thiết yếu trong cách internet hoạt động.

## Các phiên bản

Bây giờ, hãy tìm hiểu về các phiên bản khác nhau của địa chỉ IP:

### IPv4

Giao thức Internet gốc là IPv4, sử dụng ký hiệu thập phân có dấu chấm 32-bit và chỉ cho phép khoảng 4 tỷ địa chỉ IP. Ban đầu con số này là quá đủ, nhưng khi việc sử dụng internet tăng lên, chúng ta cần một thứ tốt hơn.

_Ví dụ: `102.22.192.181`_

### IPv6

IPv6 là giao thức mới được giới thiệu vào năm 1998. Việc triển khai bắt đầu vào giữa những năm 2000 và vẫn đang tiếp diễn, khi số người dùng internet tăng theo cấp số nhân.

Giao thức mới này sử dụng ký hiệu hexadecimal chữ-số 128-bit. Điều này có nghĩa là IPv6 có thể cung cấp khoảng ~340e+36 địa chỉ IP. Con số đó quá đủ để đáp ứng nhu cầu ngày càng tăng trong nhiều năm tới.

_Ví dụ: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`_

## Các loại

Hãy cùng tìm hiểu các loại địa chỉ IP:

### Public

Địa chỉ IP public là địa chỉ mà một địa chỉ chính duy nhất được gắn với toàn bộ mạng của bạn. Với loại địa chỉ IP này, mọi thiết bị được kết nối đều có cùng một địa chỉ IP.

_Ví dụ: địa chỉ IP được nhà cung cấp dịch vụ internet (ISP) cấp cho router của bạn._

### Private

Địa chỉ IP private là một số IP duy nhất được gán cho mọi thiết bị kết nối vào mạng internet của bạn, bao gồm máy tính, máy tính bảng và điện thoại thông minh dùng trong gia đình.

_Ví dụ: địa chỉ IP do router gia đình tạo ra cho các thiết bị của bạn._

### Static

Địa chỉ IP static không thay đổi và được tạo thủ công, thay vì được cấp tự động. Các địa chỉ này thường đắt hơn nhưng đáng tin cậy hơn.

_Ví dụ: thường được dùng cho những việc quan trọng như dịch vụ định vị địa lý đáng tin cậy, truy cập từ xa, lưu trữ máy chủ, v.v._

### Dynamic

Địa chỉ IP dynamic thay đổi theo thời gian và không phải lúc nào cũng giống nhau. Nó được cấp bởi máy chủ [Dynamic Host Configuration Protocol (DHCP)](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol). Địa chỉ IP dynamic là loại phổ biến nhất. Chúng rẻ hơn để triển khai và cho phép tái sử dụng địa chỉ IP trong mạng khi cần.

_Ví dụ: thường được dùng cho thiết bị tiêu dùng và mục đích cá nhân._

# Mô hình OSI

Mô hình OSI là một mô hình logic và mang tính khái niệm, định nghĩa cách giao tiếp mạng được sử dụng bởi các hệ thống mở, có khả năng kết nối và giao tiếp với các hệ thống khác. Open System Interconnection (mô hình OSI) cũng định nghĩa một mạng logic và mô tả hiệu quả việc truyền gói tin máy tính thông qua nhiều lớp giao thức khác nhau.

Mô hình OSI có thể được xem như một ngôn ngữ chung cho mạng máy tính. Nó dựa trên ý tưởng chia một hệ thống giao tiếp thành bảy lớp trừu tượng, mỗi lớp xếp chồng lên lớp trước đó.

## Tại sao mô hình OSI lại quan trọng?

Mô hình Open System Interconnection (OSI) đã định nghĩa thuật ngữ chung được dùng trong các cuộc thảo luận và tài liệu về mạng. Điều này cho phép chúng ta tách một quy trình giao tiếp rất phức tạp thành từng phần và đánh giá từng thành phần.

Dù mô hình này không được triển khai trực tiếp trong các mạng TCP/IP phổ biến ngày nay, nó vẫn có thể giúp ích nhiều hơn, chẳng hạn như:

- Giúp việc khắc phục sự cố dễ dàng hơn và xác định các mối đe dọa trên toàn bộ stack.
- Khuyến khích các nhà sản xuất phần cứng tạo ra sản phẩm mạng có thể giao tiếp với nhau qua mạng.
- Thiết yếu để phát triển tư duy ưu tiên bảo mật (security-first).
- Tách một chức năng phức tạp thành các thành phần đơn giản hơn.

## Các lớp

Bảy lớp trừu tượng của mô hình OSI được định nghĩa như sau, từ trên xuống dưới:

![osi-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/osi-model/osi-model.png)

### Application (Lớp ứng dụng)

Đây là lớp duy nhất tương tác trực tiếp với dữ liệu từ người dùng. Các ứng dụng phần mềm như trình duyệt web và ứng dụng email dựa vào lớp application để khởi tạo giao tiếp. Tuy nhiên, cần làm rõ rằng phần mềm client không thuộc lớp application; thay vào đó, lớp application chịu trách nhiệm về các giao thức và xử lý dữ liệu mà phần mềm dựa vào để hiển thị dữ liệu có ý nghĩa cho người dùng. Các giao thức lớp application bao gồm HTTP và SMTP.

### Presentation (Lớp trình bày)

Lớp presentation còn được gọi là lớp Translation. Dữ liệu từ lớp application được trích xuất tại đây và xử lý theo định dạng cần thiết để truyền qua mạng. Các chức năng của lớp presentation là dịch, mã hóa/giải mã và nén.

### Session (Lớp phiên)

Đây là lớp chịu trách nhiệm mở và đóng giao tiếp giữa hai thiết bị. Khoảng thời gian từ khi giao tiếp được mở đến khi đóng được gọi là session. Lớp session đảm bảo rằng session đủ lâu để truyền toàn bộ dữ liệu được trao đổi, sau đó nhanh chóng đóng session để tránh lãng phí tài nguyên. Lớp session cũng đồng bộ việc truyền dữ liệu bằng các checkpoint.

### Transport (Lớp vận chuyển)

Lớp transport (còn gọi là lớp 4) chịu trách nhiệm giao tiếp đầu-cuối (end-to-end) giữa hai thiết bị. Điều này bao gồm việc lấy dữ liệu từ lớp session và chia nhỏ thành các đoạn gọi là segment trước khi gửi xuống lớp Network (lớp 3). Lớp này cũng chịu trách nhiệm ghép lại các segment trên thiết bị nhận thành dữ liệu mà lớp session có thể xử lý.

### Network (Lớp mạng)

Lớp network chịu trách nhiệm truyền dữ liệu giữa hai mạng khác nhau. Lớp network chia các segment từ lớp transport thành các đơn vị nhỏ hơn, gọi là packet, trên thiết bị gửi, và ghép lại các packet này trên thiết bị nhận. Lớp network cũng tìm đường đi vật lý tốt nhất để dữ liệu đến đích; điều này được gọi là routing. Nếu hai thiết bị giao tiếp nằm trong cùng một mạng thì lớp network là không cần thiết.

### Data Link (Lớp liên kết dữ liệu)

Lớp data link rất giống lớp network, ngoại trừ việc lớp data link truyền dữ liệu giữa hai thiết bị trong cùng một mạng. Lớp data link lấy các packet từ lớp network và chia chúng thành các phần nhỏ hơn gọi là frame.

### Physical (Lớp vật lý)

Lớp này bao gồm thiết bị vật lý tham gia vào quá trình truyền dữ liệu, chẳng hạn như cáp và switch. Đây cũng là lớp mà dữ liệu được chuyển thành bit stream, tức là một chuỗi các số 1 và 0. Lớp vật lý của cả hai thiết bị cũng phải thống nhất một quy ước tín hiệu để có thể phân biệt số 1 và số 0 trên cả hai thiết bị.

# TCP và UDP

## TCP

Transmission Control Protocol (TCP) là giao thức hướng kết nối, nghĩa là sau khi kết nối đã được thiết lập, dữ liệu có thể được truyền theo cả hai chiều. TCP có sẵn cơ chế kiểm tra lỗi và đảm bảo dữ liệu được gửi đến theo đúng thứ tự đã gửi, khiến nó trở thành giao thức lý tưởng để truyền các thông tin như ảnh tĩnh, tệp dữ liệu và trang web.

![tcp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/tcp.png)

Tuy TCP đáng tin cậy theo bản chất, nhưng các cơ chế phản hồi của nó cũng gây ra overhead lớn hơn, đồng nghĩa với việc sử dụng nhiều băng thông mạng hơn.

## UDP

User Datagram Protocol (UDP) là giao thức internet đơn giản hơn, không hướng kết nối, trong đó không yêu cầu các dịch vụ kiểm tra lỗi và khôi phục. Với UDP, không có overhead khi mở kết nối, duy trì kết nối hoặc đóng kết nối. Dữ liệu được gửi liên tục đến người nhận, bất kể họ có nhận được hay không.

![udp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/udp.png)

UDP được ưa chuộng cho các giao tiếp thời gian thực như truyền broadcast hoặc multicast. Chúng ta nên dùng UDP thay vì TCP khi cần độ trễ thấp nhất và dữ liệu trễ còn tệ hơn việc mất dữ liệu.

## TCP vs UDP

TCP là giao thức hướng kết nối, trong khi UDP là giao thức không kết nối. Một khác biệt quan trọng giữa TCP và UDP là tốc độ, vì TCP chậm hơn UDP tương đối. Nhìn chung, UDP là giao thức nhanh hơn, đơn giản hơn và hiệu quả hơn nhiều, tuy nhiên, việc truyền lại các gói dữ liệu bị mất chỉ khả thi với TCP.

TCP đảm bảo việc truyền dữ liệu có thứ tự từ người dùng đến máy chủ (và ngược lại), trong khi UDP không chuyên dùng cho giao tiếp đầu-cuối, cũng không kiểm tra xem bên nhận đã sẵn sàng hay chưa.

| Tính năng           | TCP                                          | UDP                                  |
| ------------------- | -------------------------------------------- | ------------------------------------ |
| Connection          | Yêu cầu kết nối đã được thiết lập            | Giao thức không kết nối              |
| Guaranteed delivery | Có thể đảm bảo việc gửi dữ liệu              | Không thể đảm bảo việc gửi dữ liệu   |
| Re-transmission     | Có thể truyền lại các gói bị mất             | Không truyền lại các gói bị mất      |
| Speed               | Chậm hơn UDP                                 | Nhanh hơn TCP                        |
| Broadcasting        | Không hỗ trợ broadcast                       | Hỗ trợ broadcast                     |
| Use cases           | HTTPS, HTTP, SMTP, POP, FTP, v.v.            | Video streaming, DNS, VoIP, v.v.     |

# Hệ thống tên miền (DNS)

Trước đó chúng ta đã tìm hiểu về địa chỉ IP, thứ giúp mọi máy có thể kết nối với các máy khác. Nhưng như chúng ta biết, con người thoải mái với tên hơn là số. Dễ nhớ một cái tên như `google.com` hơn là một thứ như `122.250.192.232`.

Đây là lúc Domain Name System (DNS) xuất hiện. DNS là hệ thống đặt tên phân cấp và phi tập trung, dùng để chuyển đổi các tên miền dễ đọc cho con người thành địa chỉ IP.

## DNS hoạt động như thế nào

![how-dns-works](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/domain-name-system/how-dns-works.png)

Quá trình tra cứu DNS gồm tám bước sau:

1. Client gõ [example.com](http://example.com) vào trình duyệt web; truy vấn đi qua internet và được DNS resolver tiếp nhận.
2. Resolver sau đó truy vấn đệ quy một DNS root nameserver.
3. Root server phản hồi cho resolver địa chỉ của một Top-Level Domain (TLD).
4. Resolver sau đó gửi yêu cầu đến TLD `.com`.
5. TLD server phản hồi bằng một referral chứa các authoritative nameserver của [example.com](http://example.com).
Ví dụ: `ns1.example-dns.com`.
6. Cuối cùng, recursive resolver gửi truy vấn đến nameserver của domain.
7. Địa chỉ IP của [example.com](http://example.com) sau đó được nameserver trả về cho resolver.
8. DNS resolver phản hồi cho trình duyệt web với địa chỉ IP của domain được yêu cầu ban đầu.

Sau khi địa chỉ IP đã được phân giải, client có thể yêu cầu nội dung từ địa chỉ IP đó. Ví dụ, IP được phân giải có thể trả về một trang web để trình duyệt hiển thị.

## Các loại máy chủ

Bây giờ, hãy xem bốn nhóm máy chủ chính tạo nên hạ tầng DNS.

### DNS Resolver

DNS resolver (còn gọi là DNS recursive resolver) là điểm dừng đầu tiên trong một truy vấn DNS. Recursive resolver đóng vai trò trung gian giữa client và DNS nameserver. Sau khi nhận truy vấn DNS từ một web client, recursive resolver sẽ phản hồi bằng dữ liệu trong cache, hoặc gửi yêu cầu đến root nameserver, rồi đến TLD nameserver, và cuối cùng là authoritative nameserver. Sau khi nhận phản hồi từ authoritative nameserver có chứa địa chỉ IP được yêu cầu, recursive resolver gửi phản hồi về cho client.

### DNS root server

Root server nhận truy vấn từ recursive resolver có chứa tên miền, và root nameserver phản hồi bằng cách chỉ dẫn recursive resolver đến TLD nameserver tương ứng, dựa trên phần mở rộng của tên miền (`.com`, `.net`, `.org`, v.v.). Các root nameserver được giám sát bởi một tổ chức phi lợi nhuận tên là [Internet Corporation for Assigned Names and Numbers (ICANN)](https://www.icann.org).

Có 13 root nameserver DNS mà mọi recursive resolver đều biết. Lưu ý rằng dù có 13 root nameserver, không có nghĩa là hệ thống root chỉ có 13 máy. Có 13 loại root nameserver, nhưng mỗi loại có nhiều bản sao trên khắp thế giới, sử dụng [Anycast routing](https://en.wikipedia.org/wiki/Anycast) để phản hồi nhanh chóng.

### TLD nameserver

TLD nameserver lưu thông tin về tất cả các tên miền có chung phần mở rộng, chẳng hạn như `.com`, `.net`, hoặc bất kỳ phần nào sau dấu chấm cuối cùng trong một URL.

Việc quản lý TLD nameserver do [Internet Assigned Numbers Authority (IANA)](https://www.iana.org) đảm nhiệm, là một nhánh của [ICANN](https://www.icann.org). IANA chia các TLD server thành hai nhóm chính:

- **Generic top-level domains**: Các domain như `.com`, `.org`, `.net`, `.edu` và `.gov`.
- **Country code top-level domains**: Bao gồm các domain dành riêng cho một quốc gia hoặc bang. Ví dụ `.uk`, `.us`, `.ru` và `.jp`.

### Authoritative DNS server

Authoritative nameserver thường là bước cuối cùng của resolver trên hành trình tìm địa chỉ IP. Authoritative nameserver chứa thông tin riêng về tên miền mà nó phục vụ (ví dụ [google.com](http://google.com)). Nó có thể cung cấp cho recursive resolver địa chỉ IP của máy chủ được ghi trong bản ghi DNS A, hoặc nếu domain có bản ghi CNAME (alias), nó sẽ cung cấp một alias domain. Khi đó, recursive resolver phải thực hiện một lần tra cứu DNS mới hoàn toàn để lấy bản ghi từ authoritative nameserver (thường là bản ghi A chứa địa chỉ IP). Nếu không tìm thấy domain, nó trả về thông báo NXDOMAIN.

## Các loại truy vấn

Có ba loại truy vấn trong hệ thống DNS:

### Recursive

Trong truy vấn recursive, DNS client yêu cầu DNS server (thường là DNS recursive resolver) phải trả về cho client hoặc bản ghi tài nguyên được yêu cầu, hoặc một thông báo lỗi nếu resolver không tìm thấy bản ghi.

### Iterative

Trong truy vấn iterative, DNS client cung cấp một hostname và DNS resolver trả về câu trả lời tốt nhất mà nó có thể. Nếu DNS resolver có các bản ghi DNS liên quan trong cache, nó sẽ trả về chúng. Nếu không, nó chuyển client đến Root Server hoặc một Authoritative Name Server khác gần nhất với DNS zone cần thiết. Khi đó, DNS client phải lặp lại truy vấn trực tiếp đến DNS server mà nó được chuyển đến.

### Non-recursive

Truy vấn non-recursive là truy vấn mà DNS Resolver đã biết sẵn câu trả lời. Nó hoặc trả về ngay một bản ghi DNS vì đã lưu sẵn trong cache cục bộ, hoặc truy vấn một DNS Name Server có thẩm quyền đối với bản ghi đó, nghĩa là server này chắc chắn giữ đúng IP cho hostname. Trong cả hai trường hợp, không cần thêm vòng truy vấn nào (như trong truy vấn recursive hoặc iterative). Thay vào đó, phản hồi được trả ngay cho client.

## Các loại bản ghi

Các bản ghi DNS (còn gọi là zone file) là những chỉ dẫn nằm trong authoritative DNS server, cung cấp thông tin về một domain, bao gồm địa chỉ IP liên kết với domain đó và cách xử lý các yêu cầu đến domain đó.

Các bản ghi này gồm một loạt tệp văn bản được viết bằng thứ gọi là _DNS syntax_. DNS syntax chỉ là một chuỗi ký tự dùng làm lệnh, báo cho DNS server biết cần làm gì. Mọi bản ghi DNS cũng đều có một _"TTL"_, viết tắt của time-to-live, cho biết DNS server sẽ làm mới bản ghi đó bao lâu một lần.

Còn nhiều loại bản ghi khác, nhưng hiện tại, hãy xem một số loại được dùng phổ biến nhất:

- **A (Address record)**: Bản ghi chứa địa chỉ IP của một domain.
- **AAAA (IP Version 6 Address record)**: Bản ghi chứa địa chỉ IPv6 của một domain (khác với bản ghi A, vốn lưu địa chỉ IPv4).
- **CNAME (Canonical Name record)**: Chuyển tiếp một domain hoặc subdomain sang một domain khác, KHÔNG cung cấp địa chỉ IP.
- **MX (Mail exchanger record)**: Điều hướng thư đến email server.
- **TXT (Text Record)**: Bản ghi này cho phép quản trị viên lưu các ghi chú dạng văn bản. Các bản ghi này thường được dùng cho bảo mật email.
- **NS (Name Server records)**: Lưu name server của một mục DNS.
- **SOA (Start of Authority)**: Lưu thông tin quản trị về một domain.
- **SRV (Service Location record)**: Chỉ định cổng cho các dịch vụ cụ thể.
- **PTR (Reverse-lookup Pointer record)**: Cung cấp tên miền trong các truy vấn ngược (reverse lookup).
- **CERT (Certificate record)**: Lưu các chứng chỉ khóa công khai.

## Subdomain

Subdomain là một phần bổ sung của tên miền chính. Nó thường được dùng để phân tách logic một website thành các phần khác nhau. Chúng ta có thể tạo nhiều subdomain hoặc domain con trên domain chính.

Ví dụ, `blog.example.com`, trong đó `blog` là subdomain, `example` là domain chính và `.com` là top-level domain (TLD). Các ví dụ tương tự có thể là `support.example.com` hoặc `careers.example.com`.

## DNS Zone

DNS zone là một phần riêng biệt của không gian tên miền, được ủy quyền cho một pháp nhân như một cá nhân, tổ chức hoặc công ty, chịu trách nhiệm duy trì DNS zone đó. DNS zone cũng là một chức năng quản trị, cho phép kiểm soát chi tiết các thành phần DNS, chẳng hạn như authoritative name server.

## DNS Caching

DNS cache (đôi khi được gọi là DNS resolver cache) là một cơ sở dữ liệu tạm thời do hệ điều hành của máy tính duy trì, chứa bản ghi về tất cả các lần truy cập gần đây và các lần cố gắng truy cập vào website và các domain internet khác. Nói cách khác, DNS cache chỉ là bộ nhớ các lần tra cứu DNS gần đây mà máy tính có thể nhanh chóng tham chiếu khi cần xác định cách tải một website.

Hệ thống Domain Name System áp dụng time-to-live (TTL) cho mọi bản ghi DNS. TTL xác định số giây mà bản ghi có thể được cache bởi DNS client hoặc server. Khi bản ghi được lưu vào cache, giá trị TTL đi kèm với nó cũng được lưu theo. Server tiếp tục cập nhật TTL của bản ghi trong cache, đếm ngược mỗi giây. Khi giá trị này về 0, bản ghi bị xóa hoặc purge khỏi cache. Lúc đó, nếu có truy vấn cho bản ghi đó, DNS server phải bắt đầu quá trình phân giải.

## Reverse DNS

Reverse DNS lookup là truy vấn DNS để lấy tên miền liên kết với một địa chỉ IP cho trước. Đây là phép toán ngược lại với forward DNS lookup, thường dùng hơn, trong đó hệ thống DNS được truy vấn để trả về địa chỉ IP. Quá trình phân giải ngược một địa chỉ IP sử dụng bản ghi PTR. Nếu server không có bản ghi PTR, nó không thể phân giải reverse lookup.

Reverse lookup thường được các email server sử dụng. Email server kiểm tra xem một thư có đến từ server hợp lệ hay không trước khi cho thư vào mạng của mình. Nhiều email server sẽ từ chối thư từ bất kỳ server nào không hỗ trợ reverse lookup hoặc từ một server rất khó có khả năng hợp lệ.

_Lưu ý: Reverse DNS lookup không được áp dụng rộng rãi vì chúng không quan trọng đối với hoạt động bình thường của internet._

## Ví dụ

Đây là một số giải pháp DNS được quản lý phổ biến:

- [Route53](https://aws.amazon.com/route53)
- [Cloudflare DNS](https://www.cloudflare.com/dns)
- [Google Cloud DNS](https://cloud.google.com/dns)
- [Azure DNS](https://azure.microsoft.com/en-in/services/dns)
- [NS1](https://ns1.com/products/managed-dns)

# Load Balancing

Load balancing cho phép chúng ta phân phối lưu lượng mạng đến trên nhiều tài nguyên, đảm bảo tính sẵn sàng và độ tin cậy cao bằng cách chỉ gửi yêu cầu đến các tài nguyên đang hoạt động. Điều này mang lại sự linh hoạt để thêm hoặc bớt tài nguyên tùy theo nhu cầu.

![load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer.png)

Để tăng khả năng mở rộng và dự phòng, chúng ta có thể cân bằng tải ở mỗi lớp của hệ thống:

![load-balancing-layers](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer-layers.png)

## Tại sao lại cần?

Các website có lưu lượng truy cập lớn hiện nay phải phục vụ hàng trăm nghìn, nếu không muốn nói là hàng triệu yêu cầu đồng thời từ người dùng hoặc client. Để mở rộng hiệu quả về chi phí nhằm đáp ứng khối lượng lớn này, các thực hành tốt nhất của điện toán hiện đại thường yêu cầu bổ sung thêm máy chủ.

Một load balancer có thể đứng trước các máy chủ và định tuyến yêu cầu của client đến tất cả các máy chủ có khả năng xử lý, theo cách tối đa hóa tốc độ và việc sử dụng công suất. Điều này đảm bảo không có máy chủ đơn lẻ nào bị quá tải, vì điều đó có thể làm giảm hiệu năng. Nếu một máy chủ ngừng hoạt động, load balancer sẽ chuyển hướng lưu lượng sang các máy chủ còn lại đang trực tuyến. Khi một máy chủ mới được thêm vào nhóm máy chủ, load balancer sẽ tự động bắt đầu gửi yêu cầu đến máy chủ đó.

## Phân phối khối lượng công việc

Đây là chức năng cốt lõi của load balancer và có một số biến thể phổ biến:

- **Host-based**: Phân phối yêu cầu dựa trên hostname được yêu cầu.
- **Path-based**: Sử dụng toàn bộ URL để phân phối yêu cầu, thay vì chỉ hostname.
- **Content-based**: Kiểm tra nội dung thông điệp của yêu cầu. Điều này cho phép phân phối dựa trên nội dung như giá trị của một tham số.

## Các lớp

Nói chung, load balancer hoạt động ở một trong hai cấp độ:

### Network layer

Đây là load balancer hoạt động ở lớp transport của mạng, còn gọi là lớp 4. Nó định tuyến dựa trên thông tin mạng như địa chỉ IP và không thể thực hiện định tuyến dựa trên nội dung. Đây thường là các thiết bị phần cứng chuyên dụng có thể hoạt động với tốc độ cao.

### Application layer

Đây là load balancer hoạt động ở lớp application, còn gọi là lớp 7. Load balancer có thể đọc toàn bộ yêu cầu và thực hiện định tuyến dựa trên nội dung. Điều này cho phép quản lý tải dựa trên sự hiểu biết đầy đủ về lưu lượng.

## Các loại

Hãy cùng xem các loại load balancer khác nhau:

### Software

Software load balancer thường dễ triển khai hơn phiên bản phần cứng. Chúng cũng có xu hướng tiết kiệm chi phí hơn và linh hoạt hơn, và được sử dụng cùng với các môi trường phát triển phần mềm. Cách tiếp cận phần mềm mang lại sự linh hoạt trong việc cấu hình load balancer theo nhu cầu cụ thể của môi trường. Sự linh hoạt này có thể đi kèm với việc phải làm nhiều công việc hơn để thiết lập load balancer. So với phiên bản phần cứng, vốn theo kiểu hộp kín, software balancer cho phép chúng ta tự do thay đổi và nâng cấp hơn.

Software load balancer được sử dụng rộng rãi và có sẵn dưới dạng giải pháp cài đặt cần cấu hình và quản lý, hoặc dưới dạng dịch vụ cloud được quản lý.

### Hardware

Như tên gọi, hardware load balancer dựa vào phần cứng vật lý đặt tại chỗ để phân phối lưu lượng ứng dụng và mạng. Các thiết bị này có thể xử lý khối lượng lớn lưu lượng nhưng thường có giá cao và khá hạn chế về tính linh hoạt.

Hardware load balancer bao gồm firmware độc quyền, cần được bảo trì và cập nhật khi có các phiên bản mới và bản vá bảo mật.

### DNS

DNS load balancing là cách cấu hình một domain trong Domain Name System (DNS) sao cho các yêu cầu của client đến domain đó được phân phối trên một nhóm máy chủ.

Đáng tiếc, DNS load balancing có những vấn đề cố hữu làm hạn chế độ tin cậy và hiệu quả của nó. Quan trọng nhất, DNS không kiểm tra lỗi hay sự cố của máy chủ và mạng. Nó luôn trả về cùng một tập địa chỉ IP cho một domain ngay cả khi máy chủ bị ngừng hoạt động hoặc không truy cập được.

## Thuật toán định tuyến

Bây giờ, hãy thảo luận về các thuật toán định tuyến thường dùng:

- **Round-robin**: Các yêu cầu được phân phối lần lượt đến các application server.
- **Weighted Round-robin**: Mở rộng kỹ thuật Round-robin đơn giản để tính đến các đặc điểm khác nhau của máy chủ, chẳng hạn như năng lực xử lý và lưu lượng, bằng cách sử dụng trọng số có thể được quản trị viên gán thông qua bản ghi DNS.
- **Least Connections**: Yêu cầu mới được gửi đến máy chủ có ít kết nối client hiện tại nhất. Năng lực tính toán tương đối của mỗi máy chủ được xem xét khi xác định máy chủ nào có ít kết nối nhất.
- **Least Response Time**: Gửi yêu cầu đến máy chủ được chọn theo một công thức kết hợp thời gian phản hồi nhanh nhất và số kết nối đang hoạt động ít nhất.
- **Least Bandwidth**: Phương pháp này đo lưu lượng theo megabit mỗi giây (Mbps), gửi yêu cầu của client đến máy chủ có lưu lượng Mbps thấp nhất.
- **Hashing**: Phân phối yêu cầu dựa trên một khóa do chúng ta định nghĩa, chẳng hạn như địa chỉ IP của client hoặc URL của yêu cầu.

## Ưu điểm

Load balancing cũng đóng vai trò quan trọng trong việc ngăn ngừa downtime. Các ưu điểm khác của load balancing gồm:

- Scalability (khả năng mở rộng)
- Redundancy (dự phòng)
- Flexibility (tính linh hoạt)
- Efficiency (hiệu quả)

## Load balancer dự phòng

Như bạn có thể đã đoán, bản thân load balancer cũng có thể là một điểm lỗi đơn lẻ (single point of failure). Để khắc phục, có thể dùng một load balancer thứ hai hoặc `N` load balancer trong chế độ cluster.

Và nếu có phát hiện lỗi và load balancer _active_ gặp sự cố, một load balancer _passive_ khác có thể tiếp quản, giúp hệ thống chịu lỗi tốt hơn.

![redundant-load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/redundant-load-balancer.png)

## Tính năng

Dưới đây là một số tính năng thường được mong muốn ở load balancer:

- **Autoscaling**: Khởi động và tắt tài nguyên để đáp ứng nhu cầu.
- **Sticky sessions**: Khả năng gán cùng một người dùng hoặc thiết bị cho cùng một tài nguyên để duy trì trạng thái phiên trên tài nguyên đó.
- **Healthchecks**: Khả năng xác định một tài nguyên có ngừng hoạt động hoặc hoạt động kém hay không, để loại tài nguyên đó khỏi nhóm load balancing.
- **Persistence connections**: Cho phép máy chủ mở kết nối bền vững với client, chẳng hạn như WebSocket.
- **Encryption**: Xử lý các kết nối được mã hóa như TLS và SSL.
- **Certificates**: Trình bày chứng chỉ cho client và xác thực chứng chỉ của client.
- **Compression**: Nén các phản hồi.
- **Caching**: Load balancer ở lớp application có thể cung cấp khả năng cache phản hồi.
- **Logging**: Ghi log metadata của yêu cầu và phản hồi, có thể đóng vai trò là audit trail quan trọng hoặc nguồn dữ liệu analytics.
- **Request tracing**: Gán cho mỗi yêu cầu một id duy nhất phục vụ cho việc logging, giám sát và khắc phục sự cố.
- **Redirects**: Khả năng chuyển hướng một yêu cầu đến dựa trên các yếu tố như đường dẫn được yêu cầu.
- **Fixed response**: Trả về một phản hồi tĩnh cho yêu cầu, chẳng hạn như thông báo lỗi.

## Ví dụ

Sau đây là một số giải pháp load balancing được sử dụng phổ biến trong ngành:

- [Amazon Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing)
- [Azure Load Balancing](https://azure.microsoft.com/en-in/services/load-balancer)
- [GCP Load Balancing](https://cloud.google.com/load-balancing)
- [DigitalOcean Load Balancer](https://www.digitalocean.com/products/load-balancer)
- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)

# Clustering

Ở mức tổng quan, computer cluster là một nhóm từ hai máy tính trở lên, hay còn gọi là node, chạy song song để đạt được một mục tiêu chung. Điều này cho phép các khối lượng công việc gồm nhiều tác vụ nhỏ có thể song song hóa được phân phối giữa các node trong cluster. Nhờ đó, các tác vụ này có thể tận dụng sức mạnh bộ nhớ và xử lý kết hợp của mỗi máy tính để tăng hiệu năng tổng thể.

Để xây dựng một computer cluster, các node riêng lẻ phải được kết nối với mạng để cho phép giao tiếp giữa các node. Sau đó, phần mềm có thể được dùng để kết nối các node với nhau và tạo thành một cluster. Cluster có thể có một thiết bị lưu trữ dùng chung và/hoặc bộ nhớ cục bộ trên mỗi node.

![cluster](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/cluster.png)

Thông thường, ít nhất một node được chỉ định làm leader node và đóng vai trò là điểm vào của cluster. Leader node có thể chịu trách nhiệm phân công công việc đến cho các node khác và, nếu cần, tổng hợp kết quả rồi trả phản hồi cho người dùng.

Lý tưởng nhất, cluster hoạt động như thể nó là một hệ thống duy nhất. Người dùng truy cập cluster không cần biết hệ thống đó là một cluster hay một máy đơn lẻ. Hơn nữa, cluster nên được thiết kế để giảm thiểu độ trễ và ngăn ngừa tắc nghẽn trong giao tiếp giữa các node.

## Các loại

Computer cluster nhìn chung có thể được phân thành ba loại:

- Highly available hoặc fail-over
- Load balancing
- High-performance computing

## Cấu hình

Hai cấu hình high availability (HA) clustering được dùng phổ biến nhất là active-active và active-passive.

### Active-Active

![active-active](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-active.png)

Một cluster active-active thường gồm ít nhất hai node, cùng lúc chạy đồng thời cùng một loại dịch vụ. Mục đích chính của cluster active-active là đạt được load balancing. Load balancer phân phối khối lượng công việc trên tất cả các node để không node nào bị quá tải. Vì có nhiều node hơn để phục vụ, thông lượng và thời gian phản hồi cũng được cải thiện.

### Active-Passive

![active-passive](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-passive.png)

Giống như cấu hình active-active, cluster active-passive cũng gồm ít nhất hai node. Tuy nhiên, đúng như tên gọi _active-passive_ hàm ý, không phải tất cả các node đều hoạt động. Ví dụ, với hai node, nếu node thứ nhất đang hoạt động, node thứ hai phải ở trạng thái passive hoặc standby.

## Ưu điểm

Bốn ưu điểm chính của cluster computing như sau:

- High availability
- Scalability
- Performance
- Cost-effective (hiệu quả về chi phí)

## Load balancing và Clustering

Load balancing có một số đặc điểm chung với clustering, nhưng chúng là hai quy trình khác nhau. Clustering mang lại tính dự phòng và tăng dung lượng cũng như tính sẵn sàng. Các server trong cluster nhận biết lẫn nhau và cùng làm việc vì một mục tiêu chung. Nhưng với load balancing, các server không nhận biết lẫn nhau. Thay vào đó, chúng phản ứng với các yêu cầu mà chúng nhận được từ load balancer.

Chúng ta có thể kết hợp load balancing với clustering, nhưng load balancing cũng có thể áp dụng cho các trường hợp gồm nhiều server độc lập cùng chia sẻ một mục đích chung, chẳng hạn như vận hành một website, ứng dụng doanh nghiệp, web service hoặc tài nguyên IT khác.

## Thách thức

Thách thức rõ ràng nhất của clustering là độ phức tạp tăng lên khi cài đặt và bảo trì. Hệ điều hành, ứng dụng và các phụ thuộc của nó đều phải được cài đặt và cập nhật trên từng node.

Việc này còn phức tạp hơn nếu các node trong cluster không đồng nhất. Mức sử dụng tài nguyên của từng node cũng phải được giám sát chặt chẽ, và log nên được tổng hợp để đảm bảo phần mềm hoạt động đúng.

Ngoài ra, lưu trữ cũng trở nên khó quản lý hơn: thiết bị lưu trữ dùng chung phải ngăn các node ghi đè lên dữ liệu của nhau, và các distributed data store phải được giữ đồng bộ.

## Ví dụ

Clustering được sử dụng phổ biến trong ngành, và nhiều công nghệ thường cung cấp một dạng chế độ clustering nào đó. Ví dụ:

- Containers (ví dụ [Kubernetes](https://kubernetes.io), [Amazon ECS](https://aws.amazon.com/ecs))
- Databases (ví dụ [Cassandra](https://cassandra.apache.org/_/index.html), [MongoDB](https://www.mongodb.com))
- Cache (ví dụ [Redis](https://redis.io/docs/manual/scaling))

# Caching

_"Trong Khoa học Máy tính chỉ có hai điều khó: cache invalidation và đặt tên cho mọi thứ." - Phil Karlton_

![caching](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/caching.png)

Mục đích chính của cache là tăng hiệu năng truy xuất dữ liệu bằng cách giảm nhu cầu truy cập vào tầng lưu trữ nền chậm hơn. Cache đánh đổi dung lượng lấy tốc độ, thường chỉ lưu trữ một tập con dữ liệu một cách tạm thời, trái ngược với database, nơi dữ liệu thường đầy đủ và bền vững.

Cache tận dụng nguyên lý locality of reference: _"dữ liệu vừa được yêu cầu có khả năng sẽ được yêu cầu lại."_

## Caching và Memory

Giống như bộ nhớ của máy tính, cache là một bộ nhớ nhỏ gọn, hoạt động nhanh, lưu trữ dữ liệu theo nhiều cấp bậc, bắt đầu từ cấp một và tiếp tục tuần tự từ đó. Chúng được gắn nhãn L1, L2, L3, v.v. Cache cũng được ghi khi có yêu cầu, chẳng hạn khi có cập nhật và nội dung mới cần được lưu vào cache, thay thế nội dung cũ đã lưu trước đó.

Dù cache được đọc hay ghi, thao tác đều được thực hiện từng khối (block) một. Mỗi block cũng có một tag chứa vị trí dữ liệu đã được lưu trong cache. Khi dữ liệu được yêu cầu từ cache, hệ thống sẽ tìm kiếm qua các tag để tìm nội dung cần thiết ở cấp một (L1) của bộ nhớ. Nếu không tìm thấy dữ liệu đúng, các lần tìm kiếm tiếp theo được thực hiện ở L2.

Nếu dữ liệu không có ở đó, quá trình tìm kiếm tiếp tục ở L3, rồi L4, và cứ thế cho đến khi tìm thấy, sau đó dữ liệu được đọc và nạp vào. Nếu dữ liệu hoàn toàn không có trong cache, nó sẽ được ghi vào để truy xuất nhanh hơn trong lần sau.

## Cache hit và Cache miss

### Cache hit

Cache hit mô tả tình huống nội dung được phục vụ thành công từ cache. Các tag được tìm kiếm nhanh chóng trong bộ nhớ, và khi dữ liệu được tìm thấy và đọc, đó được coi là cache hit.

**Cold, Warm và Hot Cache**

Cache hit cũng có thể được mô tả là cold, warm hoặc hot. Trong mỗi trường hợp, tốc độ đọc dữ liệu được mô tả khác nhau.

Hot cache là trường hợp dữ liệu được đọc từ bộ nhớ với tốc độ _nhanh nhất_ có thể. Điều này xảy ra khi dữ liệu được lấy từ L1.

Cold cache là tốc độ đọc dữ liệu _chậm nhất_ có thể, tuy nhiên vẫn thành công nên vẫn được coi là cache hit. Dữ liệu chỉ nằm thấp hơn trong hệ thống phân cấp bộ nhớ, chẳng hạn ở L3 hoặc thấp hơn.

Warm cache dùng để mô tả dữ liệu được tìm thấy ở L2 hoặc L3. Nó không nhanh bằng hot cache, nhưng vẫn nhanh hơn cold cache. Nói chung, gọi một cache là warm nhằm diễn đạt rằng nó chậm hơn và gần với cold cache hơn là hot cache.

### Cache miss

Cache miss là trường hợp khi bộ nhớ được tìm kiếm nhưng dữ liệu không được tìm thấy. Khi điều này xảy ra, nội dung được truyền và ghi vào cache.

## Cache Invalidation

Cache invalidation là quá trình hệ thống máy tính khai báo các mục cache là không hợp lệ rồi xóa hoặc thay thế chúng. Nếu dữ liệu bị thay đổi, nó cần được invalidate trong cache; nếu không, điều này có thể gây ra hành vi ứng dụng không nhất quán. Có ba loại hệ thống caching:

### Write-through cache

![write-through-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-through-cache.png)

Dữ liệu được ghi đồng thời vào cache và database tương ứng.

**Ưu điểm**: Truy xuất nhanh, dữ liệu giữa cache và storage nhất quán hoàn toàn.

**Nhược điểm**: Độ trễ cao hơn cho các thao tác ghi.

### Write-around cache

![write-around-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-around-cache.png)

Thao tác ghi đi thẳng đến database hoặc bộ nhớ lâu dài, bỏ qua cache.

**Ưu điểm**: Có thể giảm độ trễ.

**Nhược điểm**: Nó làm tăng cache miss, vì khi cache miss, hệ thống cache phải đọc thông tin từ database. Do đó, điều này có thể dẫn đến độ trễ đọc cao hơn đối với các ứng dụng vừa ghi vừa đọc lại thông tin nhanh chóng. Việc đọc diễn ra từ back-end storage chậm hơn và chịu độ trễ cao hơn.

### Write-back cache

![write-back-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-back-cache.png)

Thao tác ghi chỉ được thực hiện vào tầng caching và được xác nhận ngay khi ghi vào cache hoàn tất. Sau đó, cache đồng bộ thao tác ghi này vào database một cách bất đồng bộ.

**Ưu điểm**: Điều này giúp giảm độ trễ và đạt thông lượng cao cho các ứng dụng ghi nhiều.

**Nhược điểm**: Có nguy cơ mất dữ liệu nếu tầng caching gặp sự cố. Chúng ta có thể cải thiện điều này bằng cách để nhiều hơn một replica xác nhận thao tác ghi trong cache.

## Chính sách loại bỏ (Eviction policies)

Sau đây là một số chính sách loại bỏ cache phổ biến nhất:

- **First In First Out (FIFO)**: Cache loại bỏ block được truy cập đầu tiên, bất kể nó đã được truy cập bao nhiêu lần trước đó.
- **Last In First Out (LIFO)**: Cache loại bỏ block được truy cập gần nhất trước, bất kể nó đã được truy cập bao nhiêu lần trước đó.
- **Least Recently Used (LRU)**: Loại bỏ các mục ít được sử dụng gần đây nhất trước.
- **Most Recently Used (MRU)**: Trái ngược với LRU, loại bỏ các mục được sử dụng gần đây nhất trước.
- **Least Frequently Used (LFU)**: Đếm số lần một mục được cần đến. Những mục được dùng ít thường xuyên nhất sẽ bị loại bỏ trước.
- **Random Replacement (RR)**: Chọn ngẫu nhiên một mục ứng viên và loại bỏ nó để giải phóng chỗ khi cần.

## Distributed Cache

![distributed-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/distributed-cache.png)

Distributed cache là hệ thống gộp bộ nhớ truy cập ngẫu nhiên (RAM) của nhiều máy tính trong mạng thành một kho dữ liệu in-memory duy nhất, dùng làm data cache để truy cập dữ liệu nhanh. Trong khi hầu hết cache truyền thống nằm trong một máy chủ vật lý hoặc một thành phần phần cứng, distributed cache có thể mở rộng vượt giới hạn bộ nhớ của một máy tính đơn lẻ bằng cách liên kết nhiều máy tính lại với nhau.

## Global Cache

![global-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/global-cache.png)

Như tên gọi, chúng ta sẽ có một cache dùng chung duy nhất mà tất cả các node ứng dụng đều sử dụng. Khi dữ liệu được yêu cầu không có trong global cache, cache có trách nhiệm tìm phần dữ liệu còn thiếu từ kho dữ liệu nền.

## Các trường hợp sử dụng

Caching có thể có nhiều ứng dụng thực tế, chẳng hạn như:

- Database Caching
- Content Delivery Network (CDN)
- Domain Name System (DNS) Caching
- API Caching

**Khi nào không nên dùng caching?**

Sau đây là một số tình huống mà chúng ta không nên dùng cache:

- Caching không hữu ích khi việc truy cập cache tốn thời gian tương đương với việc truy cập kho dữ liệu chính.
- Caching hoạt động kém hiệu quả khi các yêu cầu ít lặp lại (tính ngẫu nhiên cao), vì hiệu năng của caching đến từ các mẫu truy cập bộ nhớ lặp lại.
- Caching không hữu ích khi dữ liệu thay đổi thường xuyên, vì phiên bản trong cache sẽ bị lệch so với dữ liệu thực và kho dữ liệu chính phải được truy cập mỗi lần.

_Điều quan trọng cần lưu ý là cache không nên được dùng làm lưu trữ dữ liệu lâu dài. Chúng hầu như luôn được triển khai trên bộ nhớ volatile vì nó nhanh hơn, và do đó nên được xem là tạm thời._

## Ưu điểm

Dưới đây là một số ưu điểm của caching:

- Cải thiện hiệu năng
- Giảm độ trễ
- Giảm tải cho database
- Giảm chi phí mạng
- Tăng Read Throughput

## Ví dụ

Dưới đây là một số công nghệ caching thường được sử dụng:

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon Elasticache](https://aws.amazon.com/elasticache)
- [Aerospike](https://aerospike.com)

# Content Delivery Network (CDN)

Content delivery network (CDN) là một nhóm máy chủ phân tán theo địa lý, cùng phối hợp để cung cấp việc phân phối nội dung internet một cách nhanh chóng. Thông thường, các tệp tĩnh như HTML/CSS/JS, ảnh và video được phục vụ từ CDN.

![cdn-map](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn-map.png)

## Vì sao nên dùng CDN?

Content Delivery Network (CDN) tăng tính sẵn sàng và dự phòng của nội dung, đồng thời giảm chi phí băng thông và cải thiện bảo mật. Phục vụ nội dung từ CDN có thể cải thiện hiệu năng đáng kể, vì người dùng nhận nội dung từ các trung tâm dữ liệu gần họ, và các server của chúng ta không phải xử lý những yêu cầu mà CDN đã đáp ứng.

## CDN hoạt động như thế nào?

![cdn](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn.png)

Trong CDN, origin server chứa các phiên bản gốc của nội dung, trong khi các edge server rất nhiều và phân bố ở nhiều địa điểm trên khắp thế giới.

Để giảm thiểu khoảng cách giữa khách truy cập và server của website, CDN lưu một phiên bản đã cache của nội dung ở nhiều vị trí địa lý gọi là edge location. Mỗi edge location chứa nhiều caching server chịu trách nhiệm phân phối nội dung đến những khách truy cập gần đó.

Khi các tài nguyên tĩnh đã được cache trên tất cả các CDN server cho một vị trí cụ thể, mọi yêu cầu tài nguyên tĩnh tiếp theo từ khách truy cập website sẽ được phục vụ từ các edge server này thay vì origin, nhờ đó giảm tải cho origin và cải thiện khả năng mở rộng.

Ví dụ, khi một người ở Anh truy cập website của chúng ta, website có thể được lưu trữ tại Mỹ, họ sẽ được phục vụ từ edge location gần nhất, chẳng hạn như edge location ở London. Cách này nhanh hơn nhiều so với việc khách truy cập gửi một yêu cầu đầy đủ đến origin server, vốn sẽ làm tăng độ trễ.

## Loại CDN

CDN thường được chia thành hai loại:

### Push CDN

Push CDN nhận nội dung mới bất cứ khi nào có thay đổi trên server. Chúng ta chịu hoàn toàn trách nhiệm cung cấp nội dung, tải trực tiếp lên CDN và viết lại URL để trỏ đến CDN. Chúng ta có thể cấu hình thời điểm nội dung hết hạn và thời điểm được cập nhật. Nội dung chỉ được tải lên khi nó mới hoặc đã thay đổi, giúp giảm thiểu lưu lượng nhưng tối đa hóa dung lượng lưu trữ.

Các website có lưu lượng truy cập thấp hoặc có nội dung ít được cập nhật phù hợp với push CDN. Nội dung được đưa lên CDN một lần duy nhất, thay vì được kéo lại theo chu kỳ đều đặn.

### Pull CDN

Trong trường hợp Pull CDN, cache được cập nhật dựa trên yêu cầu. Khi client gửi yêu cầu cần lấy tài nguyên tĩnh từ CDN mà CDN chưa có, CDN sẽ lấy tài nguyên mới cập nhật từ origin server, nạp tài nguyên mới này vào cache của mình, rồi gửi tài nguyên đã cache này cho người dùng.

Khác với Push CDN, cách này cần ít bảo trì hơn vì việc cập nhật cache trên các node CDN được thực hiện dựa trên yêu cầu từ client đến origin server. Các website có lưu lượng lớn phù hợp với pull CDN, vì lưu lượng được phân bố đều hơn, chỉ những nội dung mới được yêu cầu gần đây mới được giữ lại trên CDN.

## Nhược điểm

Như chúng ta đều biết, điều tốt thường đi kèm chi phí, vì vậy hãy cùng thảo luận một số nhược điểm của CDN:

- **Phí phát sinh**: Sử dụng CDN có thể tốn kém, đặc biệt với các dịch vụ có lưu lượng cao.
- **Hạn chế**: Một số tổ chức và quốc gia đã chặn các domain hoặc địa chỉ IP của những CDN phổ biến.
- **Vị trí**: Nếu phần lớn người dùng của chúng ta nằm ở một quốc gia mà CDN không có server, dữ liệu trên website có thể phải đi xa hơn so với khi không dùng CDN nào.

## Ví dụ

Dưới đây là một số CDN được sử dụng rộng rãi:

- [Amazon CloudFront](https://aws.amazon.com/cloudfront)
- [Google Cloud CDN](https://cloud.google.com/cdn)
- [Cloudflare CDN](https://www.cloudflare.com/cdn)
- [Fastly](https://www.fastly.com/products/cdn)

# Proxy

Proxy server là một thành phần phần cứng/phần mềm trung gian nằm giữa client và backend server. Nó nhận yêu cầu từ client và chuyển tiếp chúng đến origin server. Thông thường, proxy được dùng để lọc yêu cầu, ghi log yêu cầu, hoặc đôi khi biến đổi yêu cầu (thêm/xóa header, mã hóa/giải mã, hoặc nén).

## Các loại

Có hai loại proxy:

### Forward Proxy

Forward proxy, thường được gọi là proxy, proxy server hoặc web proxy, là một server nằm trước một nhóm máy client. Khi các máy này gửi yêu cầu đến các trang và dịch vụ trên internet, proxy server sẽ chặn các yêu cầu đó rồi giao tiếp với web server thay mặt cho các client, như một người trung gian.

![forward-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/forward-proxy.png)

**Ưu điểm**

Dưới đây là một số ưu điểm của forward proxy:

- Chặn truy cập đến một số nội dung nhất định
- Cho phép truy cập nội dung [bị giới hạn theo địa lý](https://en.wikipedia.org/wiki/Geo-blocking)
- Cung cấp tính ẩn danh
- Tránh các hạn chế duyệt web khác

Mặc dù proxy mang lại lợi ích về tính ẩn danh, chúng vẫn có thể theo dõi thông tin cá nhân của chúng ta. Việc thiết lập và bảo trì proxy server có thể tốn kém và đòi hỏi cấu hình.

### Reverse Proxy

Reverse proxy là một server nằm trước một hoặc nhiều web server, chặn các yêu cầu từ client. Khi client gửi yêu cầu đến origin server của một website, các yêu cầu đó sẽ bị reverse proxy server chặn lại.

Sự khác biệt giữa forward proxy và reverse proxy rất nhỏ nhưng quan trọng. Có thể tóm tắt đơn giản như sau: forward proxy đứng trước client và đảm bảo không có origin server nào giao tiếp trực tiếp với client đó. Ngược lại, reverse proxy đứng trước origin server và đảm bảo không có client nào giao tiếp trực tiếp với origin server đó.

![reverse-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/reverse-proxy.png)

Việc đưa reverse proxy vào làm tăng độ phức tạp. Một reverse proxy đơn lẻ là một điểm lỗi duy nhất (single point of failure), còn cấu hình nhiều reverse proxy (tức là failover) làm độ phức tạp tăng thêm.

**Ưu điểm**

Dưới đây là một số ưu điểm khi sử dụng reverse proxy:

- Cải thiện bảo mật
- Caching
- Mã hóa SSL
- Load balancing
- Khả năng mở rộng và linh hoạt

## Load balancer và Reverse Proxy

Chờ đã, reverse proxy chẳng phải giống load balancer sao? Không hẳn. Load balancer hữu ích khi chúng ta có nhiều server. Thường thì load balancer định tuyến lưu lượng đến một nhóm server cùng thực hiện một chức năng, trong khi reverse proxy có thể hữu ích ngay cả khi chỉ có một web server hoặc application server. Reverse proxy cũng có thể đóng vai trò load balancer, nhưng điều ngược lại thì không đúng.

## Ví dụ

Dưới đây là một số công nghệ proxy thường được sử dụng:

- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)
- [Traefik](https://doc.traefik.io/traefik)
- [Envoy](https://www.envoyproxy.io)

# Availability

Availability là thời gian một hệ thống duy trì hoạt động để thực hiện chức năng yêu cầu trong một khoảng thời gian cụ thể. Đây là thước đo đơn giản về tỷ lệ phần trăm thời gian mà một hệ thống, dịch vụ hoặc máy móc vẫn hoạt động trong điều kiện bình thường.

## Các số 9 của availability

Availability thường được định lượng bằng uptime (hoặc downtime) theo tỷ lệ phần trăm thời gian dịch vụ khả dụng. Nó thường được đo bằng số lượng chữ số 9.

$$
Availability = \frac{Uptime}{(Uptime + Downtime)}
$$

Nếu availability là 99.00%, người ta nói hệ thống có "2 nines" availability; nếu là 99.9%, nó được gọi là "3 nines", và cứ thế tiếp tục.

| Availability (Percent)   | Downtime (Year)    | Downtime (Month)  | Downtime (Week)    |
| ------------------------ | ------------------ | ----------------- | ------------------ |
| 90% (one nine)           | 36.53 ngày         | 72 giờ            | 16.8 giờ           |
| 99% (two nines)          | 3.65 ngày          | 7.20 giờ          | 1.68 giờ           |
| 99.9% (three nines)      | 8.77 giờ           | 43.8 phút         | 10.1 phút          |
| 99.99% (four nines)      | 52.6 phút          | 4.32 phút         | 1.01 phút          |
| 99.999% (five nines)     | 5.25 phút          | 25.9 giây         | 6.05 giây          |
| 99.9999% (six nines)     | 31.56 giây         | 2.59 giây         | 604.8 mili giây    |
| 99.99999% (seven nines)  | 3.15 giây          | 263 mili giây     | 60.5 mili giây     |
| 99.999999% (eight nines) | 315.6 mili giây    | 26.3 mili giây    | 6 mili giây        |
| 99.9999999% (nine nines) | 31.6 mili giây     | 2.6 mili giây     | 0.6 mili giây      |

## Availability khi nối tiếp và song song

Nếu một dịch vụ gồm nhiều thành phần có thể gặp lỗi, availability tổng thể của dịch vụ phụ thuộc vào việc các thành phần được bố trí nối tiếp hay song song.

### Nối tiếp (Sequence)

Availability tổng thể giảm khi hai thành phần nằm nối tiếp.

$$
Availability \space (Total) = Availability \space (Foo) * Availability \space (Bar)
$$

Ví dụ, nếu `Foo` và `Bar` mỗi thành phần có availability 99.9%, availability tổng khi nối tiếp sẽ là 99.8%.

### Song song (Parallel)

Availability tổng thể tăng khi hai thành phần nằm song song.

$$
Availability \space (Total) = 1 - (1 - Availability \space (Foo)) * (1 - Availability \space (Bar))
$$

Ví dụ, nếu `Foo` và `Bar` mỗi thành phần có availability 99.9%, availability tổng khi song song sẽ là 99.9999%.

## Availability và Reliability

Nếu một hệ thống đáng tin cậy (reliable) thì nó khả dụng (available). Tuy nhiên, nếu nó khả dụng thì không nhất thiết nó đáng tin cậy. Nói cách khác, độ tin cậy cao góp phần vào availability cao, nhưng vẫn có thể đạt availability cao với một hệ thống không đáng tin cậy.

## High availability và Fault Tolerance

Cả high availability và fault tolerance đều áp dụng cho các phương pháp đảm bảo mức uptime cao. Tuy nhiên, chúng đạt được mục tiêu theo cách khác nhau.

Một hệ thống fault-tolerant không bị gián đoạn dịch vụ nhưng chi phí cao hơn đáng kể, trong khi một hệ thống highly available có gián đoạn dịch vụ tối thiểu. Fault tolerance đòi hỏi dự phòng phần cứng đầy đủ, vì nếu hệ thống chính gặp sự cố, một hệ thống khác phải tiếp quản mà không mất uptime nào.

# Scalability

Scalability là thước đo mức độ một hệ thống phản ứng với các thay đổi bằng cách thêm hoặc bớt tài nguyên để đáp ứng nhu cầu.

![scalability](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/scalability/scalability.png)

Hãy cùng thảo luận các loại scaling khác nhau:

## Vertical scaling

Vertical scaling (còn gọi là scaling up) mở rộng khả năng mở rộng của hệ thống bằng cách bổ sung thêm sức mạnh cho một máy hiện có. Nói cách khác, vertical scaling nghĩa là cải thiện khả năng của ứng dụng bằng cách tăng dung lượng phần cứng.

### Ưu điểm

- Đơn giản để triển khai
- Dễ quản lý hơn
- Dữ liệu nhất quán

### Nhược điểm

- Nguy cơ downtime cao
- Khó nâng cấp hơn
- Có thể trở thành một điểm lỗi duy nhất (single point of failure)

## Horizontal scaling

Horizontal scaling (còn gọi là scaling out) mở rộng quy mô hệ thống bằng cách thêm nhiều máy hơn. Nó cải thiện hiệu năng của server bằng cách bổ sung thêm các instance vào nhóm server hiện có, cho phép tải được phân phối đều hơn.

### Ưu điểm

- Tăng tính dự phòng
- Khả năng chịu lỗi tốt hơn
- Linh hoạt và hiệu quả
- Dễ nâng cấp hơn

### Nhược điểm

- Tăng độ phức tạp
- Dữ liệu không nhất quán
- Tăng tải lên các dịch vụ downstream

# Storage

Storage là cơ chế cho phép một hệ thống lưu giữ dữ liệu, tạm thời hoặc lâu dài. Chủ đề này thường bị bỏ qua trong bối cảnh system design, tuy nhiên, việc hiểu cơ bản về một số kỹ thuật lưu trữ phổ biến là rất quan trọng, vì nó giúp chúng ta tinh chỉnh các thành phần lưu trữ. Hãy cùng thảo luận một số khái niệm lưu trữ quan trọng:

## RAID

RAID (Redundant Array of Independent Disks) là cách lưu cùng một dữ liệu trên nhiều ổ cứng hoặc ổ SSD để bảo vệ dữ liệu khi một ổ bị hỏng.

Tuy nhiên, có nhiều cấp độ RAID khác nhau, và không phải cấp độ nào cũng nhằm mục đích cung cấp tính dự phòng. Hãy cùng thảo luận một số cấp độ RAID thường được sử dụng:

- **RAID 0**: Còn gọi là striping, dữ liệu được chia đều trên tất cả các ổ trong mảng.
- **RAID 1**: Còn gọi là mirroring, ít nhất hai ổ chứa bản sao chính xác của cùng một bộ dữ liệu. Nếu một ổ hỏng, các ổ khác vẫn hoạt động.
- **RAID 5**: Striping với parity. Yêu cầu ít nhất 3 ổ, chia dữ liệu trên nhiều ổ như RAID 0, nhưng đồng thời có parity được phân tán trên các ổ.
- **RAID 6**: Striping với double parity. RAID 6 tương tự RAID 5, nhưng dữ liệu parity được ghi vào hai ổ.
- **RAID 10**: Kết hợp striping và mirroring từ RAID 0 và RAID 1. Nó đảm bảo an toàn bằng cách nhân bản toàn bộ dữ liệu sang các ổ phụ, đồng thời sử dụng striping trên từng nhóm ổ để tăng tốc độ truyền dữ liệu.

### So sánh

Hãy so sánh tất cả các đặc điểm của các cấp độ RAID khác nhau:

| Features             | RAID 0   | RAID 1               | RAID 5               | RAID 6                      | RAID 10                                  |
| -------------------- | -------- | -------------------- | -------------------- | --------------------------- | ---------------------------------------- |
| Description          | Striping | Mirroring            | Striping with Parity | Striping with double parity | Striping and Mirroring                   |
| Minimum Disks        | 2        | 2                    | 3                    | 4                           | 4                                        |
| Read Performance     | High     | High                 | High                 | High                        | High                                     |
| Write Performance    | High     | Medium               | High                 | High                        | Medium                                   |
| Cost                 | Low      | High                 | Low                  | Low                         | High                                     |
| Fault Tolerance      | None     | Single-drive failure | Single-drive failure | Two-drive failure           | Up to one disk failure in each sub-array |
| Capacity Utilization | 100%     | 50%                  | 67%-94%              | 50%-80%                     | 50%                                      |

## Volumes

Volume là một lượng lưu trữ cố định trên đĩa hoặc băng từ. Thuật ngữ volume thường được dùng như một từ đồng nghĩa với bản thân bộ lưu trữ, nhưng một đĩa đơn có thể chứa nhiều volume hoặc một volume có thể trải trên nhiều đĩa.

## File storage

File storage là giải pháp lưu trữ dữ liệu dưới dạng các tệp và trình bày cho người dùng cuối dưới dạng cấu trúc thư mục phân cấp. Ưu điểm chính là cung cấp giải pháp thân thiện với người dùng để lưu và truy xuất tệp. Để tìm một tệp trong file storage, cần có đường dẫn đầy đủ của tệp. Giải pháp này tiết kiệm, dễ cấu trúc và thường được tìm thấy trên ổ cứng, nghĩa là chúng hiển thị giống hệt nhau đối với người dùng và trên ổ cứng.

Ví dụ: [Amazon EFS](https://aws.amazon.com/efs), [Azure files](https://azure.microsoft.com/en-in/services/storage/files), [Google Cloud Filestore](https://cloud.google.com/filestore), v.v.

## Block storage

Block storage chia dữ liệu thành các khối (block) và lưu chúng như những phần riêng biệt. Mỗi khối dữ liệu được gán một định danh duy nhất, cho phép hệ thống lưu trữ đặt các mảnh dữ liệu nhỏ hơn ở bất kỳ nơi nào thuận tiện nhất.

Block storage cũng tách dữ liệu khỏi môi trường người dùng, cho phép dữ liệu được trải trên nhiều môi trường. Điều này tạo ra nhiều đường dẫn đến dữ liệu và cho phép người dùng truy xuất nhanh chóng. Khi người dùng hoặc ứng dụng yêu cầu dữ liệu từ hệ thống block storage, hệ thống lưu trữ bên dưới sẽ ghép các khối dữ liệu lại và trình bày dữ liệu cho người dùng hoặc ứng dụng

Ví dụ: [Amazon EBS](https://aws.amazon.com/ebs).

## Object Storage

Object storage, còn được gọi là object-based storage, chia các tệp dữ liệu thành những phần gọi là object. Sau đó, nó lưu các object này trong một kho lưu trữ duy nhất, kho này có thể trải rộng trên nhiều hệ thống được kết nối mạng.

Ví dụ: [Amazon S3](https://aws.amazon.com/s3), [Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs), [Google Cloud Storage](https://cloud.google.com/storage), v.v.

## NAS

NAS (Network Attached Storage) là một thiết bị lưu trữ kết nối với mạng, cho phép lưu trữ và truy xuất dữ liệu từ một vị trí trung tâm cho những người dùng mạng được ủy quyền. Thiết bị NAS rất linh hoạt, nghĩa là khi cần thêm dung lượng, chúng ta có thể bổ sung vào phần đã có. Nó nhanh hơn, ít tốn kém hơn, và mang lại mọi lợi ích của public cloud ngay tại chỗ, giúp chúng ta kiểm soát hoàn toàn.

## HDFS

Hadoop Distributed File System (HDFS) là một hệ thống tệp phân tán được thiết kế để chạy trên phần cứng thông dụng (commodity hardware). HDFS có khả năng chịu lỗi rất cao và được thiết kế để triển khai trên phần cứng giá rẻ. HDFS cung cấp khả năng truy cập thông lượng cao đến dữ liệu ứng dụng và phù hợp với các ứng dụng có tập dữ liệu lớn. Nó có nhiều điểm tương đồng với các hệ thống tệp phân tán hiện có.

HDFS được thiết kế để lưu trữ đáng tin cậy các tệp rất lớn trên nhiều máy trong một cluster lớn. Nó lưu mỗi tệp dưới dạng một chuỗi các block, tất cả các block trong một tệp ngoại trừ block cuối cùng đều có cùng kích thước. Các block của một tệp được nhân bản để đảm bảo khả năng chịu lỗi.

# Databases và DBMS

## Database là gì?

Database là một tập hợp có tổ chức các thông tin, hay dữ liệu có cấu trúc, thường được lưu trữ dưới dạng điện tử trong một hệ thống máy tính. Database thường được kiểm soát bởi một Database Management System (DBMS). Dữ liệu và DBMS, cùng với các ứng dụng liên quan đến chúng, được gọi chung là một database system, thường được rút gọn thành database.

## DBMS là gì?

Database thường cần một chương trình phần mềm quản lý database toàn diện, được gọi là Database Management System (DBMS). DBMS đóng vai trò là giao diện giữa database và người dùng cuối hoặc các chương trình, cho phép người dùng truy xuất, cập nhật và quản lý cách thông tin được tổ chức và tối ưu hóa. DBMS cũng hỗ trợ việc giám sát và kiểm soát database, cho phép thực hiện nhiều thao tác quản trị như theo dõi hiệu năng, tinh chỉnh, sao lưu và khôi phục.

## Các thành phần

Dưới đây là một số thành phần phổ biến được tìm thấy ở nhiều database khác nhau:

### Schema

Vai trò của schema là định nghĩa hình dạng của một cấu trúc dữ liệu và chỉ rõ loại dữ liệu nào được đặt ở đâu. Schema có thể được áp dụng chặt chẽ trên toàn bộ database, áp dụng lỏng lẻo trên một phần của database, hoặc thậm chí không tồn tại.

### Table

Mỗi table chứa nhiều cột giống như trong một bảng tính. Một table có thể chỉ có hai cột hoặc lên đến hàng trăm cột, tùy thuộc vào loại thông tin được đưa vào table.

### Column

Một column chứa một tập các giá trị dữ liệu thuộc một kiểu nhất định, mỗi giá trị ứng với một dòng trong database. Column có thể chứa giá trị văn bản, số, enum, timestamp, v.v.

### Row

Dữ liệu trong table được ghi theo từng row. Có thể có hàng nghìn hoặc hàng triệu row trong một table chứa một loại thông tin nhất định.

## Các loại

![database-types](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/databases-and-dbms/database-types.png)

Dưới đây là các loại database khác nhau:

- **[SQL](https://karanpratapsingh.com/courses/system-design/sql-databases)**
- **[NoSQL](https://karanpratapsingh.com/courses/system-design/nosql-databases)**
  - Document
  - Key-value
  - Graph
  - Timeseries
  - Wide column
  - Multi-model

SQL và NoSQL database là những chủ đề rộng và sẽ được thảo luận riêng trong [SQL databases](https://karanpratapsingh.com/courses/system-design/sql-databases) và [NoSQL databases](https://karanpratapsingh.com/courses/system-design/nosql-databases). Hãy tìm hiểu cách chúng so sánh với nhau trong [SQL vs NoSQL databases](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases).

## Thách thức

Một số thách thức thường gặp khi vận hành database ở quy mô lớn:

- **Tiếp nhận sự gia tăng đáng kể về khối lượng dữ liệu**: Sự bùng nổ dữ liệu đến từ cảm biến, máy móc kết nối và hàng chục nguồn khác.
- **Đảm bảo an toàn dữ liệu**: Các vụ rò rỉ dữ liệu xảy ra ở khắp nơi ngày nay, việc đảm bảo dữ liệu an toàn nhưng vẫn dễ truy cập đối với người dùng ngày càng quan trọng.
- **Theo kịp nhu cầu**: Doanh nghiệp cần truy cập dữ liệu theo thời gian thực để hỗ trợ việc ra quyết định kịp thời và tận dụng các cơ hội mới.
- **Quản lý và bảo trì database cùng hạ tầng**: Khi database ngày càng phức tạp và khối lượng dữ liệu tăng lên, doanh nghiệp phải chi trả thêm để thuê nhân sự quản lý database.
- **Loại bỏ giới hạn về khả năng mở rộng**: Một doanh nghiệp phải phát triển nếu muốn tồn tại, và việc quản lý dữ liệu phải phát triển cùng với nó. Nhưng rất khó dự đoán công ty sẽ cần bao nhiêu dung lượng, đặc biệt với database đặt tại chỗ (on-premises).
- **Đảm bảo yêu cầu về data residency, data sovereignty hoặc độ trễ**: Một số tổ chức có trường hợp sử dụng phù hợp hơn khi chạy tại chỗ. Trong những trường hợp đó, các hệ thống được kỹ thuật hóa, cấu hình sẵn và tối ưu sẵn để chạy database là lựa chọn lý tưởng.

# SQL databases

SQL (hay relational) database là một tập hợp các mục dữ liệu có mối quan hệ được định nghĩa trước giữa chúng. Các mục này được tổ chức thành một tập các table với column và row. Table được dùng để lưu thông tin về các đối tượng cần được biểu diễn trong database. Mỗi column trong table chứa một loại dữ liệu nhất định và một field lưu giá trị thực của một thuộc tính. Các row trong table biểu diễn một tập hợp các giá trị liên quan của một đối tượng hoặc thực thể.

Mỗi row trong table có thể được đánh dấu bằng một định danh duy nhất gọi là primary key, và các row giữa nhiều table có thể liên kết với nhau bằng foreign key. Dữ liệu này có thể được truy cập theo nhiều cách khác nhau mà không cần tổ chức lại chính các table. SQL database thường tuân theo [mô hình nhất quán ACID](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#acid).

## Materialized views

Materialized view là một tập dữ liệu được tính toán sẵn, suy ra từ một đặc tả truy vấn và được lưu để sử dụng sau. Vì dữ liệu đã được tính toán trước, việc truy vấn một materialized view nhanh hơn so với việc thực thi truy vấn trên base table của view. Sự khác biệt về hiệu năng này có thể rất đáng kể khi một truy vấn được chạy thường xuyên hoặc đủ phức tạp.

Nó cũng cho phép tách tập con dữ liệu và cải thiện hiệu năng của các truy vấn phức tạp chạy trên tập dữ liệu lớn, giúp giảm tải mạng. Materialized view còn có những công dụng khác, nhưng chủ yếu được dùng cho hiệu năng và replication.

## N+1 query problem

N+1 query problem xảy ra khi data access layer thực thi thêm N câu lệnh SQL để lấy cùng dữ liệu mà lẽ ra có thể được lấy khi thực thi câu truy vấn SQL chính. Giá trị N càng lớn, số truy vấn được thực thi càng nhiều và tác động đến hiệu năng càng lớn.

Vấn đề này thường thấy trong GraphQL và các công cụ ORM (Object-Relational Mapping), và có thể được giải quyết bằng cách tối ưu câu truy vấn SQL hoặc dùng dataloader để gom các yêu cầu liên tiếp thành một yêu cầu dữ liệu duy nhất ở bên dưới.

## Ưu điểm

Hãy xem một số ưu điểm của việc dùng relational database:

- Đơn giản và chính xác
- Dễ truy cập
- Nhất quán dữ liệu
- Linh hoạt

## Nhược điểm

Dưới đây là các nhược điểm của relational database:

- Tốn kém để bảo trì
- Khó tiến hóa schema
- Ảnh hưởng hiệu năng (join, denormalization, v.v.)
- Khó mở rộng do khả năng horizontal scalability kém

## Ví dụ

Dưới đây là một số relational database thường được sử dụng:

- [PostgreSQL](https://www.postgresql.org)
- [MySQL](https://www.mysql.com)
- [MariaDB](https://mariadb.org)
- [Amazon Aurora](https://aws.amazon.com/rds/aurora)

# NoSQL databases

NoSQL là một nhóm rộng bao gồm mọi database không dùng SQL làm ngôn ngữ truy cập dữ liệu chính. Các loại database này đôi khi còn được gọi là non-relational database. Khác với relational database, dữ liệu trong NoSQL database không bắt buộc phải tuân theo một schema định nghĩa trước. NoSQL database tuân theo [mô hình nhất quán BASE](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#base).

Dưới đây là các loại NoSQL database khác nhau:

### Document

Document database (còn gọi là document-oriented database hoặc document store) là database lưu thông tin dưới dạng các document. Đây là các database đa dụng, phục vụ nhiều trường hợp sử dụng cho cả ứng dụng giao dịch lẫn ứng dụng phân tích.

**Ưu điểm**

- Trực quan và linh hoạt
- Dễ dàng mở rộng theo chiều ngang
- Không có schema

**Nhược điểm**

- Không có schema
- Không quan hệ (non-relational)

**Ví dụ**

- [MongoDB](https://www.mongodb.com)
- [Amazon DocumentDB](https://aws.amazon.com/documentdb)
- [CouchDB](https://couchdb.apache.org)

### Key-value

Một trong những loại NoSQL database đơn giản nhất, key-value database lưu dữ liệu thành một nhóm các cặp key-value, mỗi cặp gồm hai mục dữ liệu. Chúng đôi khi cũng được gọi là key-value store.

**Ưu điểm**

- Đơn giản và có hiệu năng cao
- Khả năng mở rộng cao khi lưu lượng lớn
- Quản lý session
- Tra cứu được tối ưu

**Nhược điểm**

- CRUD cơ bản
- Không thể lọc theo giá trị
- Thiếu khả năng indexing và scanning
- Không được tối ưu cho các truy vấn phức tạp

**Ví dụ**

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Aerospike](https://aerospike.com)

### Graph

Graph database là một NoSQL database sử dụng cấu trúc đồ thị cho các truy vấn ngữ nghĩa, với node, edge và property để biểu diễn và lưu trữ dữ liệu thay vì table hoặc document.

Đồ thị liên kết các mục dữ liệu trong kho với một tập các node và edge, trong đó edge biểu diễn mối quan hệ giữa các node. Các mối quan hệ này cho phép dữ liệu trong kho được liên kết trực tiếp với nhau và trong nhiều trường hợp có thể được truy xuất chỉ với một thao tác.

**Ưu điểm**

- Tốc độ truy vấn
- Linh hoạt và nhanh nhạy
- Biểu diễn dữ liệu rõ ràng

**Nhược điểm**

- Phức tạp
- Không có ngôn ngữ truy vấn chuẩn hóa

**Trường hợp sử dụng**

- Phát hiện gian lận
- Hệ thống gợi ý (recommendation engine)
- Mạng xã hội
- Lập bản đồ mạng

**Ví dụ**

- [Neo4j](https://neo4j.com)
- [ArangoDB](https://www.arangodb.com)
- [Amazon Neptune](https://aws.amazon.com/neptune)
- [JanusGraph](https://janusgraph.org)

### Time series

Time-series database là database được tối ưu cho dữ liệu có gắn dấu thời gian, hay dữ liệu chuỗi thời gian.

**Ưu điểm**

- Chèn và truy xuất nhanh
- Lưu trữ dữ liệu hiệu quả

**Trường hợp sử dụng**

- Dữ liệu IoT
- Phân tích metrics
- Giám sát ứng dụng
- Hiểu xu hướng tài chính

**Ví dụ**

- [InfluxDB](https://www.influxdata.com)
- [Apache Druid](https://druid.apache.org)

### Wide column

Wide column database, còn gọi là wide column store, không phụ thuộc schema. Dữ liệu được lưu trong các column family, thay vì trong row và column.

**Ưu điểm**

- Khả năng mở rộng cao, có thể xử lý petabyte dữ liệu
- Lý tưởng cho các ứng dụng big data thời gian thực

**Nhược điểm**

- Tốn kém
- Thời gian ghi tăng lên

**Trường hợp sử dụng**

- Phân tích kinh doanh
- Lưu trữ dữ liệu theo thuộc tính (attribute-based)

**Ví dụ**

- [BigTable](https://cloud.google.com/bigtable)
- [Apache Cassandra](https://cassandra.apache.org)
- [ScyllaDB](https://www.scylladb.com)

### Multi-model

Multi-model database kết hợp nhiều mô hình database khác nhau (tức là relational, graph, key-value, document, v.v.) thành một backend tích hợp duy nhất. Điều này có nghĩa là chúng có thể đáp ứng nhiều kiểu dữ liệu, index, truy vấn khác nhau và lưu dữ liệu theo nhiều hơn một mô hình.

**Ưu điểm**

- Linh hoạt
- Phù hợp với các dự án phức tạp
- Dữ liệu nhất quán

**Nhược điểm**

- Phức tạp
- Ít trưởng thành hơn

**Ví dụ**

- [ArangoDB](https://www.arangodb.com)
- [Azure Cosmos DB](https://azure.microsoft.com/en-in/services/cosmos-db)
- [Couchbase](https://www.couchbase.com)

# SQL vs NoSQL databases

Trong thế giới database có hai loại giải pháp chính: SQL (relational) và NoSQL (non-relational) database. Cả hai khác nhau ở cách chúng được xây dựng, loại thông tin chúng lưu trữ và cách lưu trữ. Relational database có cấu trúc và có schema định nghĩa trước, trong khi non-relational database không có cấu trúc, phân tán và có schema động.

## Khác biệt ở mức cao

Dưới đây là một số khác biệt ở mức cao giữa SQL và NoSQL:

### Storage

SQL lưu dữ liệu trong table, trong đó mỗi row biểu diễn một thực thể và mỗi column biểu diễn một điểm dữ liệu về thực thể đó.

NoSQL database có các mô hình lưu trữ dữ liệu khác nhau như key-value, graph, document, v.v.

### Schema

Trong SQL, mỗi bản ghi tuân theo một schema cố định, nghĩa là các column phải được quyết định và chọn trước khi nhập dữ liệu, và mỗi row phải có dữ liệu cho từng column. Schema có thể được thay đổi sau này, nhưng việc này đòi hỏi sửa đổi database thông qua migration.

Trong khi đó, với NoSQL, schema là động. Field có thể được thêm ngay khi cần, và mỗi _bản ghi_ (hoặc tương đương) không nhất thiết phải chứa dữ liệu cho mọi _field_.

### Querying

SQL database dùng SQL (structured query language) để định nghĩa và thao tác dữ liệu, rất mạnh mẽ.

Trong NoSQL database, truy vấn tập trung vào một tập hợp các document. Các database khác nhau có cú pháp truy vấn khác nhau.

### Scalability

Trong hầu hết các tình huống phổ biến, SQL database có khả năng mở rộng theo chiều dọc (vertical), điều này có thể trở nên rất tốn kém. Có thể mở rộng relational database trên nhiều server, nhưng đây là một quá trình khó khăn và tốn thời gian.

Ngược lại, NoSQL database có khả năng mở rộng theo chiều ngang (horizontal), nghĩa là chúng ta có thể dễ dàng thêm server vào hạ tầng NoSQL để xử lý lưu lượng lớn. Bất kỳ phần cứng thông dụng giá rẻ hoặc cloud instance nào cũng có thể chạy NoSQL database, nhờ đó tiết kiệm chi phí hơn nhiều so với mở rộng theo chiều dọc. Nhiều công nghệ NoSQL cũng tự động phân phối dữ liệu trên các server.

### Reliability

Đại đa số relational database tuân thủ ACID. Vì vậy, xét về độ tin cậy dữ liệu và đảm bảo an toàn khi thực hiện giao dịch, SQL database vẫn là lựa chọn đáng tin hơn.

Hầu hết các giải pháp NoSQL hy sinh việc tuân thủ ACID để đổi lấy hiệu năng và khả năng mở rộng.

## Lý do lựa chọn

Như mọi khi, chúng ta nên chọn công nghệ phù hợp hơn với yêu cầu. Vì vậy, hãy xem một số lý do để chọn database dựa trên SQL hoặc NoSQL:

**Với SQL**
- Dữ liệu có cấu trúc với schema nghiêm ngặt
- Dữ liệu quan hệ
- Cần join phức tạp
- Giao dịch (transactions)
- Tra cứu theo index rất nhanh

**Với NoSQL**

- Schema động hoặc linh hoạt
- Dữ liệu phi quan hệ
- Không cần join phức tạp
- Khối lượng công việc rất nặng về dữ liệu
- Thông lượng IOPS rất cao

# Database Replication

Replication là quá trình chia sẻ thông tin để đảm bảo tính nhất quán giữa các tài nguyên dự phòng, chẳng hạn như nhiều database, nhằm cải thiện độ tin cậy, khả năng chịu lỗi hoặc khả năng truy cập.

## Master-Slave Replication

Master phục vụ cả đọc lẫn ghi, đồng thời sao chép các thao tác ghi đến một hoặc nhiều slave, các slave này chỉ phục vụ đọc. Slave cũng có thể nhân bản thêm các slave khác theo kiểu cây. Nếu master ngừng hoạt động, hệ thống có thể tiếp tục chạy ở chế độ chỉ đọc cho đến khi một slave được nâng cấp thành master hoặc một master mới được cấp phát.

![master-slave-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-slave-replication.png)

### Ưu điểm

- Việc sao lưu toàn bộ database gần như không ảnh hưởng đến master.
- Ứng dụng có thể đọc từ slave mà không ảnh hưởng đến master.
- Slave có thể được tắt và đồng bộ lại với master mà không gây downtime.

### Nhược điểm

- Replication làm tăng thêm phần cứng và độ phức tạp.
- Có thể downtime và mất dữ liệu khi master gặp sự cố.
- Trong kiến trúc master-slave, mọi thao tác ghi đều phải thực hiện trên master.
- Số lượng slave đọc càng nhiều, lượng dữ liệu cần replicate càng lớn, làm tăng replication lag.

## Master-Master Replication

Cả hai master đều phục vụ đọc/ghi và phối hợp với nhau. Nếu một trong hai master ngừng hoạt động, hệ thống vẫn có thể tiếp tục hoạt động với cả đọc và ghi.

![master-master-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-master-replication.png)

### Ưu điểm

- Ứng dụng có thể đọc từ cả hai master.
- Phân phối tải ghi trên cả hai node master.
- Failover đơn giản, tự động và nhanh chóng.

### Nhược điểm

- Cấu hình và triển khai không đơn giản như master-slave.
- Hoặc nhất quán lỏng lẻo, hoặc độ trễ ghi tăng do đồng bộ.
- Xử lý xung đột (conflict resolution) trở nên quan trọng khi số node ghi tăng lên và độ trễ tăng.

## Synchronous vs Asynchronous replication

Điểm khác biệt chính giữa synchronous và asynchronous replication nằm ở cách dữ liệu được ghi vào bản sao. Trong synchronous replication, dữ liệu được ghi đồng thời vào primary storage và bản sao. Do đó, bản chính và bản sao luôn được đồng bộ.

Ngược lại, asynchronous replication sao chép dữ liệu sang bản sao sau khi dữ liệu đã được ghi vào primary storage. Dù quá trình replication có thể diễn ra gần như theo thời gian thực, việc replication thường được thực hiện theo lịch trình hơn và tiết kiệm chi phí hơn.

# Indexes

Index là khái niệm quen thuộc trong database, được dùng để cải thiện tốc độ các thao tác truy xuất dữ liệu trên kho dữ liệu. Index đánh đổi việc tăng overhead lưu trữ và làm chậm thao tác ghi (vì không chỉ phải ghi dữ liệu mà còn phải cập nhật index) để lấy lợi ích đọc nhanh hơn. Index được dùng để định vị dữ liệu nhanh chóng mà không phải duyệt qua từng row trong table database. Index có thể được tạo từ một hoặc nhiều column của table, làm nền tảng cho cả tra cứu ngẫu nhiên nhanh chóng lẫn truy cập hiệu quả các bản ghi đã được sắp xếp.

![indexes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/indexes.png)

Index là một cấu trúc dữ liệu có thể được hình dung như mục lục, trỏ đến vị trí nơi dữ liệu thực sự nằm. Vì vậy, khi tạo index trên một column của table, chúng ta lưu column đó cùng một con trỏ đến toàn bộ row trong index. Index cũng được dùng để tạo các góc nhìn khác nhau của cùng một dữ liệu. Với tập dữ liệu lớn, đây là cách tuyệt vời để chỉ định các bộ lọc hoặc cách sắp xếp khác nhau mà không cần tạo thêm nhiều bản sao dữ liệu.

Một đặc tính mà index trong database có thể có là **dense** hoặc **sparse**. Mỗi đặc tính này đi kèm với những đánh đổi riêng. Hãy xem cách mỗi loại index hoạt động:

## Dense Index

Trong dense index, một bản ghi index được tạo cho mỗi row của table. Các bản ghi có thể được định vị trực tiếp vì mỗi bản ghi của index chứa giá trị khóa tìm kiếm và con trỏ đến bản ghi thực tế.

![dense-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/dense-index.png)

Dense index đòi hỏi bảo trì nhiều hơn sparse index khi ghi, vì mọi row đều phải có một mục, database phải duy trì index khi insert, update và delete. Việc có mục cho mọi row cũng khiến dense index tốn nhiều bộ nhớ hơn. Ưu điểm của dense index là các giá trị có thể được tìm thấy nhanh chóng chỉ bằng binary search. Dense index cũng không áp đặt yêu cầu sắp xếp nào lên dữ liệu.

## Sparse Index

Trong sparse index, các bản ghi index chỉ được tạo cho một số bản ghi.

![sparse-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/sparse-index.png)

Sparse index đòi hỏi ít bảo trì hơn dense index khi ghi vì nó chỉ chứa một tập con các giá trị. Gánh nặng bảo trì nhẹ hơn này khiến các thao tác insert, update và delete nhanh hơn. Ít mục hơn cũng đồng nghĩa với việc index sử dụng ít bộ nhớ hơn. Việc tìm dữ liệu chậm hơn vì thường phải quét qua trang sau binary search. Sparse index cũng là tùy chọn khi làm việc với dữ liệu đã được sắp xếp.

# Normalization và Denormalization

## Thuật ngữ

Trước khi đi xa hơn, hãy xem một số thuật ngữ thường dùng trong normalization và denormalization.

### Keys

**Primary key**: Một column hoặc nhóm column có thể dùng để định danh duy nhất mỗi row của table.

**Composite key**: Primary key gồm nhiều column.

**Super key**: Tập hợp tất cả các khóa có thể định danh duy nhất mọi row có trong table.

**Candidate key**: Các thuộc tính định danh duy nhất các row trong table.

**Foreign key**: Là một tham chiếu đến primary key của một table khác.

**Alternate key**: Các khóa không phải primary key được gọi là alternate key.

**Surrogate key**: Giá trị do hệ thống tạo ra để định danh duy nhất mỗi mục trong table khi không có column nào khác có thể đảm nhận thuộc tính của primary key.

### Dependencies

**Partial dependency**: Xảy ra khi primary key xác định một số thuộc tính khác.

**Functional dependency**: Là mối quan hệ tồn tại giữa hai thuộc tính, thường là giữa primary key và một thuộc tính không phải khóa trong cùng một table.

**Transitive functional dependency**: Xảy ra khi một thuộc tính không phải khóa xác định một thuộc tính khác.

### Anomalies

Database anomaly xảy ra khi có lỗi trong database do lên kế hoạch sai hoặc lưu mọi thứ trong một database phẳng. Vấn đề này thường được giải quyết bằng quá trình normalization.

Có ba loại database anomaly:

**Insertion anomaly**: Xảy ra khi chúng ta không thể chèn một số thuộc tính vào database nếu không có sự hiện diện của các thuộc tính khác.

**Update anomaly**: Xảy ra khi có dữ liệu dư thừa và cập nhật một phần. Nói cách khác, một cập nhật đúng cho database cần thêm các hành động khác như thêm, xóa hoặc cả hai.

**Deletion anomaly**: Xảy ra khi việc xóa một số dữ liệu đòi hỏi phải xóa cả dữ liệu khác.

**Ví dụ**

Hãy xem xét bảng sau đây chưa được normalize:

| ID  | Name   | Role              | Team |
| --- | ------ | ----------------- | ---- |
| 1   | Peter  | Software Engineer | A    |
| 2   | Brian  | DevOps Engineer   | B    |
| 3   | Hailey | Product Manager   | C    |
| 4   | Hailey | Product Manager   | C    |
| 5   | Steve  | Frontend Engineer | D    |

Giả sử chúng ta tuyển một người mới tên "John" nhưng người này có thể chưa được phân công team ngay lập tức. Điều này sẽ gây ra _insertion anomaly_ vì thuộc tính team chưa có.

Tiếp theo, giả sử Hailey ở Team C được thăng chức. Để phản ánh thay đổi đó trong database và đảm bảo tính nhất quán, chúng ta cần cập nhật 2 row, điều này có thể gây ra _update anomaly_.

Cuối cùng, chúng ta muốn xóa Team B, nhưng để làm vậy cũng phải xóa thêm các thông tin khác như tên và vai trò. Đây là một ví dụ về _deletion anomaly_.

## Normalization

Normalization là quá trình tổ chức dữ liệu trong database. Điều này bao gồm việc tạo các table và thiết lập mối quan hệ giữa các table đó theo các quy tắc nhằm bảo vệ dữ liệu và làm cho database linh hoạt hơn bằng cách loại bỏ dư thừa và phụ thuộc không nhất quán.

### Tại sao cần normalization?

Mục tiêu của normalization là loại bỏ dữ liệu dư thừa và đảm bảo dữ liệu nhất quán. Một database được normalize đầy đủ cho phép cấu trúc của nó được mở rộng để chứa các loại dữ liệu mới mà không phải thay đổi nhiều cấu trúc hiện có. Nhờ vậy, các ứng dụng tương tác với database ít bị ảnh hưởng nhất.

### Các dạng chuẩn (Normal forms)

Normal form là một loạt hướng dẫn nhằm đảm bảo database được normalize. Hãy thảo luận một số dạng chuẩn thiết yếu:

**1NF**

Để một table ở dạng chuẩn thứ nhất (1NF), nó cần tuân theo các quy tắc sau:

- Không được phép có nhóm lặp (repeating groups).
- Xác định mỗi tập dữ liệu liên quan bằng một primary key.
- Mỗi tập dữ liệu liên quan nên có một table riêng.
- Không được phép trộn nhiều kiểu dữ liệu trong cùng một column.

**2NF**

Để một table ở dạng chuẩn thứ hai (2NF), nó cần tuân theo các quy tắc sau:

- Thỏa mãn dạng chuẩn thứ nhất (1NF).
- Không được có bất kỳ partial dependency nào.

**3NF**

Để một table ở dạng chuẩn thứ ba (3NF), nó cần tuân theo các quy tắc sau:

- Thỏa mãn dạng chuẩn thứ hai (2NF).
- Không được phép có transitive functional dependency.

**BCNF**

Boyce-Codd normal form (hay BCNF) là phiên bản mạnh hơn một chút của dạng chuẩn thứ ba (3NF), được dùng để xử lý một số loại anomaly mà 3NF theo định nghĩa ban đầu chưa giải quyết được. Đôi khi nó cũng được gọi là dạng chuẩn 3.5 (3.5NF).

Để một table ở dạng chuẩn Boyce-Codd (BCNF), nó cần tuân theo các quy tắc sau:

- Thỏa mãn dạng chuẩn thứ ba (3NF).
- Với mọi functional dependency X → Y, X phải là super key.

_Còn có các dạng chuẩn khác như 4NF, 5NF và 6NF nhưng chúng ta sẽ không thảo luận ở đây. Hãy xem [video tuyệt vời này](https://www.youtube.com/watch?v=GFQaEYEc8_8) để tìm hiểu chi tiết._

Trong relational database, một quan hệ thường được mô tả là _"normalized"_ nếu nó đạt dạng chuẩn thứ ba. Hầu hết các quan hệ 3NF đều không có insertion, update và deletion anomaly.

Như nhiều quy tắc và đặc tả chính thức khác, các tình huống thực tế không phải lúc nào cũng cho phép tuân thủ hoàn hảo. Nếu bạn quyết định vi phạm một trong ba quy tắc đầu tiên của normalization, hãy đảm bảo ứng dụng của bạn lường trước được các vấn đề có thể xảy ra, chẳng hạn như dữ liệu dư thừa và phụ thuộc không nhất quán.

### Ưu điểm

Dưới đây là một số ưu điểm của normalization:

- Giảm dữ liệu dư thừa.
- Thiết kế dữ liệu tốt hơn.
- Tăng tính nhất quán dữ liệu.
- Đảm bảo tính toàn vẹn tham chiếu (referential integrity).

### Nhược điểm

Hãy xem một số nhược điểm của normalization:

- Thiết kế dữ liệu phức tạp.
- Hiệu năng chậm hơn.
- Tăng chi phí bảo trì.
- Cần nhiều join hơn.

## Denormalization

Denormalization là một kỹ thuật tối ưu database trong đó chúng ta thêm dữ liệu dư thừa vào một hoặc nhiều table. Điều này có thể giúp tránh các phép join tốn kém trong relational database. Nó cố gắng cải thiện hiệu năng đọc để đổi lấy một phần hiệu năng ghi. Các bản sao dữ liệu dư thừa được ghi vào nhiều table để tránh các phép join đắt đỏ.

Khi dữ liệu được phân tán bằng các kỹ thuật như federation và sharding, việc quản lý join trên mạng làm độ phức tạp tăng thêm. Denormalization có thể giúp tránh được những phép join phức tạp như vậy.

_Lưu ý: Denormalization không có nghĩa là đảo ngược normalization._

### Ưu điểm

Hãy xem một số ưu điểm của denormalization:

- Truy xuất dữ liệu nhanh hơn.
- Viết truy vấn dễ hơn.
- Giảm số lượng table.
- Thuận tiện trong quản lý.

### Nhược điểm

Dưới đây là một số nhược điểm của denormalization:

- Thao tác insert và update tốn kém.
- Tăng độ phức tạp của thiết kế database.
- Tăng dữ liệu dư thừa.
- Nhiều khả năng xảy ra không nhất quán dữ liệu hơn.

# Mô hình nhất quán ACID và BASE

Hãy cùng thảo luận về hai mô hình nhất quán ACID và BASE.

## ACID

Thuật ngữ ACID là viết tắt của Atomicity (tính nguyên tử), Consistency (tính nhất quán), Isolation (tính cô lập) và Durability (tính bền vững). Các thuộc tính ACID được dùng để duy trì tính toàn vẹn dữ liệu trong quá trình xử lý giao dịch.

Để duy trì tính nhất quán trước và sau một giao dịch, relational database tuân theo các thuộc tính ACID. Hãy cùng tìm hiểu các thuật ngữ này:

### Atomic

Tất cả các thao tác trong một giao dịch đều thành công, hoặc mọi thao tác đều bị rollback.

### Consistent

Khi giao dịch hoàn thành, database vẫn ở trạng thái đúng về cấu trúc.

### Isolated

Các giao dịch không tranh chấp với nhau. Việc truy cập dữ liệu có tranh chấp được database điều tiết để các giao dịch dường như được thực thi tuần tự.

### Durable

Khi giao dịch đã hoàn thành và các thao tác ghi, cập nhật đã được ghi xuống đĩa, chúng sẽ tồn tại trong hệ thống ngay cả khi xảy ra lỗi hệ thống.

## BASE

Với lượng dữ liệu ngày càng tăng và yêu cầu high availability cao, cách thiết kế database cũng thay đổi đáng kể. Để tăng khả năng mở rộng đồng thời đạt high availability, chúng ta chuyển logic từ database sang các server riêng. Theo cách này, database trở nên độc lập hơn và tập trung vào chính quá trình lưu trữ dữ liệu.

Trong thế giới NoSQL database, giao dịch ACID ít phổ biến hơn vì một số database đã nới lỏng yêu cầu về tính nhất quán tức thời, độ mới của dữ liệu và độ chính xác để đổi lấy các lợi ích khác như khả năng mở rộng và khả năng phục hồi.

Các thuộc tính BASE lỏng lẻo hơn nhiều so với đảm bảo ACID, nhưng không có ánh xạ trực tiếp 1-1 giữa hai mô hình nhất quán này. Hãy cùng tìm hiểu các thuật ngữ sau:

### Basic Availability

Database dường như hoạt động phần lớn thời gian.

### Soft-state

Các store không bắt buộc phải nhất quán khi ghi, và các replica khác nhau cũng không nhất thiết phải nhất quán với nhau mọi lúc.

### Eventual consistency

Dữ liệu có thể không nhất quán ngay lập tức nhưng cuối cùng sẽ trở nên nhất quán. Việc đọc trong hệ thống vẫn có thể thực hiện, dù kết quả có thể chưa chính xác do chưa nhất quán.

## Đánh đổi giữa ACID và BASE

Không có câu trả lời đúng tuyệt đối cho việc ứng dụng của chúng ta cần mô hình nhất quán ACID hay BASE. Cả hai mô hình được thiết kế để đáp ứng các yêu cầu khác nhau. Khi chọn database, chúng ta cần cân nhắc các thuộc tính của cả hai mô hình cũng như yêu cầu của ứng dụng.

Với tính nhất quán lỏng lẻo của BASE, các lập trình viên cần hiểu biết hơn và chặt chẽ hơn về dữ liệu nhất quán nếu chọn BASE store cho ứng dụng. Điều quan trọng là phải nắm rõ hành vi BASE của database đã chọn và làm việc trong những ràng buộc đó.

Mặt khác, việc lập kế hoạch để đối phó với các giới hạn của BASE đôi khi có thể là một nhược điểm lớn khi so với sự đơn giản của giao dịch ACID. Một database hoàn toàn ACID là lựa chọn hoàn hảo cho những trường hợp sử dụng mà độ tin cậy và tính nhất quán dữ liệu là thiết yếu.

# CAP Theorem

CAP theorem phát biểu rằng một hệ thống phân tán chỉ có thể đảm bảo hai trong ba đặc tính mong muốn: Consistency (nhất quán), Availability (sẵn sàng) và Partition tolerance (chịu phân vùng mạng) (CAP).

![cap-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/cap-theorem/cap-theorem.png)

Hãy cùng xem chi tiết ba đặc tính của hệ thống phân tán mà CAP theorem đề cập đến.

### Consistency

Consistency nghĩa là mọi client đều thấy cùng một dữ liệu tại cùng một thời điểm, bất kể họ kết nối với node nào. Để điều này xảy ra, mỗi khi dữ liệu được ghi vào một node, nó phải được chuyển tiếp hoặc sao chép ngay lập tức sang tất cả các node trong hệ thống trước khi thao tác ghi được coi là "thành công".

### Availability

Availability nghĩa là mọi client gửi yêu cầu dữ liệu đều nhận được phản hồi, ngay cả khi một hoặc nhiều node bị sập.

### Partition tolerance

Partition tolerance nghĩa là hệ thống tiếp tục hoạt động bất chấp việc mất tin nhắn hoặc lỗi một phần. Một hệ thống chịu được phân vùng có thể chịu đựng bất kỳ mức độ lỗi mạng nào không dẫn đến việc toàn bộ mạng bị lỗi. Dữ liệu được nhân bản đủ trên các tổ hợp node và mạng để giữ hệ thống hoạt động qua các sự cố gián đoạn.

## Đánh đổi giữa Consistency và Availability

Chúng ta sống trong thế giới vật lý và không thể đảm bảo sự ổn định của mạng, vì vậy các distributed database buộc phải chọn Partition Tolerance (P). Điều này kéo theo sự đánh đổi giữa Consistency (C) và Availability (A).

### CA database

CA database đảm bảo tính nhất quán và tính sẵn sàng trên tất cả các node. Nó không thể làm điều này nếu có phân vùng giữa bất kỳ hai node nào trong hệ thống, và do đó không thể đảm bảo khả năng chịu lỗi.

**Ví dụ**: [PostgreSQL](https://www.postgresql.org), [MariaDB](https://mariadb.org).

### CP database

CP database đảm bảo tính nhất quán và khả năng chịu phân vùng, đổi lại là tính sẵn sàng. Khi có phân vùng giữa bất kỳ hai node nào, hệ thống phải tắt node không nhất quán cho đến khi phân vùng được giải quyết.

**Ví dụ**: [MongoDB](https://www.mongodb.com), [Apache HBase](https://hbase.apache.org).

### AP database

AP database đảm bảo tính sẵn sàng và khả năng chịu phân vùng, đổi lại là tính nhất quán. Khi xảy ra phân vùng, tất cả các node vẫn khả dụng, nhưng những node nằm ở phía "sai" của phân vùng có thể trả về phiên bản dữ liệu cũ hơn so với các node khác. Khi phân vùng được giải quyết, AP database thường đồng bộ lại các node để sửa mọi sự không nhất quán trong hệ thống.

**Ví dụ**: [Apache Cassandra](https://cassandra.apache.org), [CouchDB](https://couchdb.apache.org).

# PACELC Theorem

PACELC theorem là một phần mở rộng của CAP theorem. CAP theorem phát biểu rằng khi xảy ra network partitioning (P) trong một hệ thống phân tán, chúng ta phải chọn giữa Availability (A) và Consistency (C).

PACELC mở rộng CAP theorem bằng cách đưa độ trễ (latency - L) vào như một thuộc tính bổ sung của hệ thống phân tán. Theorem phát biểu rằng else (E), tức là ngay cả khi hệ thống đang hoạt động bình thường mà không có phân vùng, chúng ta vẫn phải chọn giữa latency (L) và consistency (C).

_PACELC theorem lần đầu tiên được mô tả bởi [Daniel J. Abadi](https://scholar.google.com/citations?user=zxeEF2gAAAAJ)._

![pacelc-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/pacelc-theorem/pacelc-theorem.png)

PACELC theorem được phát triển để khắc phục một hạn chế quan trọng của CAP theorem: nó không đề cập đến hiệu năng hoặc độ trễ.

Ví dụ, theo CAP theorem, một database có thể được coi là khả dụng nếu truy vấn trả về phản hồi sau 30 ngày. Rõ ràng, độ trễ như vậy là không thể chấp nhận được đối với bất kỳ ứng dụng thực tế nào.

# Transactions

Transaction là một chuỗi các thao tác database được coi là một _"đơn vị công việc duy nhất"_. Các thao tác trong một transaction hoặc đều thành công, hoặc đều thất bại. Theo cách này, khái niệm transaction hỗ trợ tính toàn vẹn dữ liệu khi một phần của hệ thống gặp sự cố. Không phải database nào cũng chọn hỗ trợ giao dịch ACID, thường là vì họ ưu tiên các tối ưu hóa khác vốn khó hoặc về mặt lý thuyết không thể triển khai cùng lúc.

_Thông thường, relational database hỗ trợ giao dịch ACID, còn non-relational database thì không (có ngoại lệ)._

## Các trạng thái

Một transaction trong database có thể ở một trong các trạng thái sau:

![transaction-states](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/transactions/transaction-states.png)

### Active

Ở trạng thái này, transaction đang được thực thi. Đây là trạng thái ban đầu của mọi transaction.

### Partially Committed

Khi một transaction thực thi thao tác cuối cùng của nó, nó được coi là ở trạng thái partially committed.

### Committed

Nếu một transaction thực thi thành công tất cả các thao tác, nó được coi là committed. Mọi tác động của nó giờ đây được ghi nhận vĩnh viễn trên hệ thống database.

### Failed

Transaction được coi là ở trạng thái failed nếu bất kỳ kiểm tra nào do hệ thống khôi phục của database thực hiện không thành công. Một transaction failed không thể tiếp tục xử lý.

### Aborted

Nếu bất kỳ kiểm tra nào thất bại và transaction đã đến trạng thái failed, recovery manager sẽ rollback tất cả các thao tác ghi của nó trên database để đưa database về trạng thái ban đầu, trước khi transaction được thực thi. Các transaction ở trạng thái này được coi là aborted.

Module khôi phục của database có thể chọn một trong hai thao tác sau khi transaction bị abort:

- Khởi động lại transaction
- Hủy transaction

### Terminated

Nếu không có rollback nào hoặc transaction đến từ _trạng thái committed_, thì hệ thống ở trạng thái nhất quán và sẵn sàng cho transaction mới, còn transaction cũ được kết thúc (terminated).

# Distributed Transactions

Distributed transaction là một tập các thao tác trên dữ liệu được thực hiện trên hai hoặc nhiều database. Nó thường được điều phối giữa các node riêng biệt kết nối qua mạng, nhưng cũng có thể trải trên nhiều database trên cùng một server.

## Tại sao cần distributed transactions?

Khác với giao dịch ACID trên một database duy nhất, distributed transaction liên quan đến việc thay đổi dữ liệu trên nhiều database. Do đó, xử lý distributed transaction phức tạp hơn, vì database phải điều phối việc commit hoặc rollback các thay đổi trong một transaction như một đơn vị tự chứa.

Nói cách khác, tất cả các node phải commit, hoặc tất cả phải abort và toàn bộ transaction được rollback. Đây là lý do chúng ta cần distributed transactions.

Bây giờ, hãy xem một số giải pháp phổ biến cho distributed transactions:

## Two-Phase commit

![two-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/two-phase-commit.png)

Giao thức two-phase commit (2PC) là một thuật toán phân tán điều phối tất cả các tiến trình tham gia vào một distributed transaction để quyết định commit hay abort (rollback) transaction.

Giao thức này đạt được mục tiêu của nó ngay cả trong nhiều trường hợp lỗi hệ thống tạm thời, và vì vậy được sử dụng rộng rãi. Tuy nhiên, nó không có khả năng chống chịu mọi cấu hình lỗi có thể xảy ra, và trong trường hợp hiếm gặp, cần can thiệp thủ công để khắc phục kết quả.

Giao thức này yêu cầu một coordinator node, về cơ bản điều phối và giám sát transaction trên các node khác nhau. Coordinator cố gắng thiết lập sự đồng thuận giữa một tập các tiến trình qua hai pha, do đó có tên gọi như vậy.

### Các pha

Two-phase commit bao gồm các pha sau:

**Prepare phase**

Prepare phase liên quan đến việc coordinator node thu thập sự đồng thuận từ từng participant node. Transaction sẽ bị abort trừ khi mọi node đều phản hồi rằng chúng đã _prepared_.

**Commit phase**

Nếu tất cả participant phản hồi với coordinator rằng chúng đã _prepared_, coordinator sẽ yêu cầu tất cả các node commit transaction. Nếu có lỗi xảy ra, transaction sẽ được rollback.

### Các vấn đề

Các vấn đề sau có thể phát sinh trong giao thức two-phase commit:

- Điều gì xảy ra nếu một trong các node bị crash?
- Điều gì xảy ra nếu chính coordinator bị crash?
- Đây là một giao thức blocking.

## Three-phase commit

![three-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/three-phase-commit.png)

Three-phase commit (3PC) là một phần mở rộng của two-phase commit trong đó commit phase được chia thành hai pha. Điều này giúp giải quyết vấn đề blocking xảy ra trong giao thức two-phase commit.

### Các pha

Three-phase commit bao gồm các pha sau:

**Prepare phase**

Pha này giống với two-phase commit.

**Pre-commit phase**

Coordinator phát đi thông điệp pre-commit và tất cả các node tham gia phải xác nhận. Nếu một participant không nhận được thông điệp này kịp thời, transaction sẽ bị abort.

**Commit phase**

Bước này cũng tương tự như giao thức two-phase commit.

### Tại sao pre-commit phase hữu ích?

Pre-commit phase thực hiện các việc sau:

- Nếu các participant node được tìm thấy trong pha này, điều đó có nghĩa là _mọi_ participant đã hoàn thành pha đầu tiên. Việc hoàn thành prepare phase được đảm bảo.
- Mọi pha giờ đây đều có thể timeout để tránh chờ đợi vô thời hạn.

## Sagas

![sagas](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/sagas.png)

Saga là một chuỗi các local transaction. Mỗi local transaction cập nhật database và phát đi một thông điệp hoặc sự kiện để kích hoạt local transaction tiếp theo trong saga. Nếu một local transaction thất bại vì vi phạm quy tắc nghiệp vụ, saga sẽ thực thi một loạt compensating transaction để hoàn tác các thay đổi do các local transaction trước đó thực hiện.

### Điều phối (Coordination)

Có hai cách triển khai phổ biến:

- **Choreography**: Mỗi local transaction phát đi các domain event để kích hoạt local transaction trong các service khác.
- **Orchestration**: Một orchestrator cho các participant biết cần thực thi local transaction nào.

### Các vấn đề

- Saga pattern đặc biệt khó debug.
- Có nguy cơ xảy ra phụ thuộc vòng (cyclic dependency) giữa các saga participant.
- Thiếu sự cô lập dữ liệu giữa các participant gây ra thách thức về durability.
- Việc kiểm thử khó khăn vì tất cả các service phải đang chạy để mô phỏng một transaction.

# Sharding

Trước khi thảo luận về sharding, hãy nói về data partitioning:

## Data Partitioning

Data partitioning là kỹ thuật chia nhỏ một database thành nhiều phần nhỏ hơn. Đây là quá trình tách một database hoặc một table ra trên nhiều máy để cải thiện khả năng quản lý, hiệu năng và tính sẵn sàng của database.

### Các phương pháp

Có nhiều cách khác nhau để quyết định cách chia một application database thành nhiều DB nhỏ hơn. Dưới đây là hai phương pháp phổ biến nhất được nhiều ứng dụng quy mô lớn sử dụng:

**Horizontal Partitioning (hay Sharding)**

Trong chiến lược này, chúng ta chia dữ liệu table theo chiều ngang dựa trên khoảng giá trị được định nghĩa bởi _partition key_. Nó còn được gọi là **_database sharding_**.

**Vertical Partitioning**

Trong vertical partitioning, chúng ta phân vùng dữ liệu theo chiều dọc dựa trên các column. Chúng ta chia table thành các table nhỏ hơn với ít phần tử hơn, và mỗi phần nằm trong một partition riêng.

Trong bài này, chúng ta sẽ tập trung cụ thể vào sharding.

## Sharding là gì?

Sharding là một kiến trúc database liên quan đến _horizontal partitioning_, tức là việc tách các row của một table thành nhiều table khác nhau, được gọi là _partition_ hoặc _shard_. Mỗi partition có cùng schema và các column, nhưng chỉ chứa một tập con của dữ liệu chung. Tương tự, dữ liệu được lưu trong mỗi partition là duy nhất và độc lập với dữ liệu trong các partition khác.

![sharding](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/sharding/sharding.png)

Lý do để sharding dữ liệu là: sau một mức nhất định, mở rộng theo chiều ngang bằng cách thêm nhiều máy sẽ rẻ hơn và khả thi hơn so với mở rộng theo chiều dọc bằng cách bổ sung các server mạnh. Sharding có thể được triển khai ở cả tầng ứng dụng lẫn tầng database.

## Tiêu chí phân vùng

Có rất nhiều tiêu chí để phân vùng dữ liệu. Một số tiêu chí phổ biến nhất là:

### Hash-Based

Chiến lược này chia các row vào các partition khác nhau dựa trên một thuật toán hash, thay vì nhóm các row database theo index liên tục.

Nhược điểm của phương pháp này là việc thêm/xóa database server một cách động trở nên tốn kém.

### List-Based

Trong list-based partitioning, mỗi partition được định nghĩa và chọn dựa trên danh sách các giá trị trong một column, thay vì một tập các khoảng giá trị liên tục.

### Range Based

Range partitioning ánh xạ dữ liệu đến các partition khác nhau dựa trên khoảng giá trị của partition key. Nói cách khác, chúng ta phân vùng table sao cho mỗi partition chứa các row nằm trong một khoảng do partition key định nghĩa.

Các khoảng nên liên tiếp nhưng không chồng lấn, trong đó mỗi khoảng xác định một cận dưới và cận trên không bao gồm cho một partition. Mọi giá trị partition key bằng hoặc lớn hơn cận trên của khoảng sẽ được thêm vào partition tiếp theo.

### Composite

Đúng như tên gọi, composite partitioning phân vùng dữ liệu dựa trên hai hoặc nhiều kỹ thuật phân vùng. Ở đây, trước tiên chúng ta phân vùng dữ liệu bằng một kỹ thuật, sau đó mỗi partition được chia nhỏ thêm thành các sub-partition bằng cùng hoặc một phương pháp khác.

## Ưu điểm

Nhưng tại sao chúng ta cần sharding? Dưới đây là một số ưu điểm:

- **Availability**: Mang lại tính độc lập về mặt logic cho database đã phân vùng, đảm bảo tính sẵn sàng cao cho ứng dụng. Ở đây, từng partition có thể được quản lý độc lập.
- **Scalability**: Tăng khả năng mở rộng bằng cách phân tán dữ liệu trên nhiều partition.
- **Security**: Giúp cải thiện bảo mật của hệ thống bằng cách lưu dữ liệu nhạy cảm và không nhạy cảm ở các partition khác nhau. Điều này có thể mang lại khả năng quản lý và bảo mật tốt hơn cho dữ liệu nhạy cảm.
- **Query Performance**: Cải thiện hiệu năng của hệ thống. Thay vì truy vấn toàn bộ database, hệ thống chỉ cần truy vấn một partition nhỏ hơn.
- **Data Manageability**: Chia table và index thành các đơn vị nhỏ hơn, dễ quản lý hơn.

## Nhược điểm

- **Complexity**: Sharding làm tăng độ phức tạp của hệ thống nói chung.
- **Joins across shards**: Khi database đã được phân vùng và trải trên nhiều máy, thường không khả thi để thực hiện các join trải qua nhiều shard. Các join như vậy sẽ không hiệu quả về hiệu năng vì dữ liệu phải được lấy từ nhiều server.
- **Rebalancing**: Nếu phân phối dữ liệu không đồng đều hoặc một shard chịu quá nhiều tải, khi đó chúng ta phải cân bằng lại các shard để các yêu cầu được phân phối đều nhất có thể giữa các shard.

## Khi nào nên dùng sharding?

Dưới đây là một số lý do khiến sharding có thể là lựa chọn phù hợp:

- Tận dụng phần cứng sẵn có thay vì các máy cấu hình cao.
- Duy trì dữ liệu ở các khu vực địa lý riêng biệt.
- Mở rộng nhanh chóng bằng cách thêm shard.
- Hiệu năng tốt hơn vì mỗi máy chịu ít tải hơn.
- Khi cần nhiều kết nối đồng thời hơn.

# Consistent Hashing

Trước tiên, hãy hiểu vấn đề mà chúng ta đang cố giải quyết.

## Tại sao cần điều này?

Trong các phương pháp phân phối dựa trên hash truyền thống, chúng ta dùng một hàm hash để băm các partition key (ví dụ request ID hoặc IP). Sau đó, chúng ta lấy modulo với tổng số node (server hoặc database). Kết quả cho chúng ta node nơi cần định tuyến yêu cầu.

![simple-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/simple-hashing.png)

$$
\begin{align*}
& Hash(key_1) \to H_1 \bmod N = Node_0 \\
& Hash(key_2) \to H_2 \bmod N = Node_1 \\
& Hash(key_3) \to H_3 \bmod N = Node_2 \\
& ... \\
& Hash(key_n) \to H_n \bmod N = Node_{n-1}
\end{align*}
$$

Trong đó,

`key`: Request ID hoặc IP.

`H`: Kết quả của hàm hash.

`N`: Tổng số node.

`Node`: Node nơi yêu cầu sẽ được định tuyến đến.

Vấn đề ở đây là nếu thêm hoặc bớt một node, `N` sẽ thay đổi, nghĩa là chiến lược ánh xạ sẽ bị phá vỡ vì cùng một yêu cầu giờ sẽ ánh xạ đến một server khác. Kết quả là phần lớn yêu cầu sẽ phải được phân phối lại, điều này rất kém hiệu quả.

Chúng ta muốn phân phối đều các yêu cầu giữa các node sao cho có thể thêm hoặc bớt node với công sức tối thiểu. Do đó, chúng ta cần một sơ đồ phân phối không phụ thuộc trực tiếp vào số lượng node (hoặc server), để khi thêm hoặc bớt node, số lượng key cần di chuyển được giảm thiểu.

Consistent hashing giải quyết bài toán khả năng mở rộng theo chiều ngang này bằng cách đảm bảo rằng mỗi khi scale lên hoặc xuống, chúng ta không phải sắp xếp lại tất cả các key hay chạm vào tất cả các server.

Bây giờ khi đã hiểu vấn đề, hãy thảo luận chi tiết về consistent hashing.

## Cách hoạt động

Consistent Hashing là một sơ đồ hash phân tán hoạt động độc lập với số lượng node trong một distributed hash table bằng cách gán cho chúng một vị trí trên một vòng tròn trừu tượng, gọi là hash ring. Điều này cho phép server và đối tượng mở rộng mà không ảnh hưởng đến toàn bộ hệ thống.

![consistent-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/consistent-hashing.png)

Dùng consistent hashing, chỉ `K/N` dữ liệu cần được phân phối lại.

$$
R = K/N
$$

Trong đó,

`R`: Dữ liệu cần được phân phối lại.

`K`: Số lượng partition key.

`N`: Số lượng node.

Kết quả của hàm hash là một khoảng, giả sử `0...m-1`, mà chúng ta có thể biểu diễn trên hash ring. Chúng ta hash các yêu cầu và phân bố chúng trên vòng tròn tùy theo kết quả. Tương tự, chúng ta cũng hash các node và đặt chúng trên cùng vòng tròn đó.

$$
\begin{align*}
& Hash(key_1) = P_1 \\
& Hash(key_2) = P_2 \\
& Hash(key_3) = P_3 \\
& ... \\
& Hash(key_n) = P_{m-1}
\end{align*}
$$

Trong đó,

`key`: Request/Node ID hoặc IP.

`P`: Vị trí trên hash ring.

`m`: Tổng phạm vi của hash ring.

Khi một yêu cầu đến, chúng ta chỉ cần định tuyến nó đến node gần nhất theo chiều kim đồng hồ (cũng có thể ngược chiều kim đồng hồ). Điều này có nghĩa là nếu một node mới được thêm vào hoặc bị loại bỏ, chúng ta chỉ cần dùng node gần nhất và chỉ _một phần_ yêu cầu cần được định tuyến lại.

Về lý thuyết, consistent hashing nên phân phối tải đều, tuy nhiên trên thực tế điều này không xảy ra. Thông thường, việc phân phối tải không đồng đều và một server có thể phải xử lý phần lớn yêu cầu, trở thành _hotspot_, tức là điểm nghẽn của hệ thống. Chúng ta có thể khắc phục bằng cách thêm node, nhưng điều đó có thể tốn kém.

Hãy xem cách chúng ta có thể giải quyết các vấn đề này.

## Virtual Nodes

Để đảm bảo tải được phân phối đều hơn, chúng ta có thể đưa ra khái niệm virtual node, đôi khi còn được gọi là VNode.

Thay vì gán một vị trí duy nhất cho mỗi node, khoảng hash được chia thành nhiều khoảng nhỏ hơn, và mỗi physical node được gán nhiều trong số các khoảng nhỏ này. Mỗi khoảng con được coi là một VNode. Do đó, virtual node về cơ bản là các physical node hiện có được ánh xạ nhiều lần lên hash ring, nhằm giảm thiểu thay đổi về khoảng được gán cho một node.

![virtual-nodes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/virtual-nodes.png)

Để làm điều này, chúng ta có thể dùng `k` hàm hash.

$$
\begin{align*}
& Hash_1(key_1) = P_1 \\
& Hash_2(key_2) = P_2 \\
& Hash_3(key_3) = P_3 \\
& . . . \\
& Hash_k(key_n) = P_{m-1}
\end{align*}
$$

Trong đó,

`key`: Request/Node ID hoặc IP.

`k`: Số lượng hàm hash.

`P`: Vị trí trên hash ring.

`m`: Tổng phạm vi của hash ring.

Vì VNode giúp trải tải đều hơn trên các physical node trong cluster bằng cách chia khoảng hash thành các khoảng con nhỏ hơn, điều này giúp đẩy nhanh quá trình cân bằng lại sau khi thêm hoặc bớt node. Nó cũng giúp giảm xác suất xuất hiện hotspot.

## Data Replication

Để đảm bảo high availability và durability, consistent hashing nhân bản mỗi mục dữ liệu lên nhiều `N` node trong hệ thống, trong đó giá trị `N` tương đương với _replication factor_.

Replication factor là số node sẽ nhận bản sao của cùng một dữ liệu. Trong các hệ thống nhất quán cuối cùng (eventually consistent), việc này được thực hiện bất đồng bộ.

## Ưu điểm

Dưới đây là một số ưu điểm của consistent hashing:

- Làm cho việc scale lên và xuống nhanh chóng trở nên dễ dự đoán hơn.
- Tạo điều kiện cho việc phân vùng và nhân bản giữa các node.
- Cho phép khả năng mở rộng và tính sẵn sàng.
- Giảm hotspot.

## Nhược điểm

Dưới đây là một số nhược điểm của consistent hashing:

- Làm tăng độ phức tạp.
- Lỗi lan truyền (cascading failure).
- Việc phân phối tải vẫn có thể không đồng đều.
- Quản lý key có thể tốn kém khi các node gặp lỗi tạm thời.

## Ví dụ

Dưới đây là một số ví dụ về nơi consistent hashing được sử dụng:

- Phân vùng dữ liệu trong [Apache Cassandra](https://cassandra.apache.org).
- Phân phối tải trên nhiều storage host trong [Amazon DynamoDB](https://aws.amazon.com/dynamodb).

# Database Federation

Federation (hay functional partitioning) tách database theo chức năng. Kiến trúc federation làm cho nhiều physical database khác nhau xuất hiện như một logical database duy nhất đối với người dùng cuối.

Tất cả các thành phần trong federation được liên kết với nhau bởi một hoặc nhiều federal schema, thể hiện điểm chung về dữ liệu trong toàn bộ federation. Các federated schema này được dùng để xác định thông tin mà các thành phần của federation có thể chia sẻ, đồng thời cung cấp nền tảng chung để chúng giao tiếp với nhau.

![database-federation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-federation/database-federation.png)

Federation cũng cung cấp một góc nhìn gắn kết, thống nhất về dữ liệu được tổng hợp từ nhiều nguồn. Các nguồn dữ liệu cho hệ thống federated có thể bao gồm database và nhiều dạng dữ liệu có cấu trúc và phi cấu trúc khác.

## Đặc điểm

Hãy xem một số đặc điểm chính của federated database:

- **Transparency**: Federated database che giấu sự khác biệt của người dùng và cách triển khai của các nguồn dữ liệu nền. Vì vậy, người dùng không cần biết dữ liệu được lưu ở đâu.
- **Heterogeneity**: Các nguồn dữ liệu có thể khác nhau ở nhiều khía cạnh. Hệ thống federated database có thể xử lý các phần cứng, giao thức mạng, mô hình dữ liệu khác nhau, v.v.
- **Extensibility**: Có thể cần các nguồn mới để đáp ứng nhu cầu thay đổi của doanh nghiệp. Một hệ thống federated database tốt cần làm cho việc thêm nguồn mới trở nên dễ dàng.
- **Autonomy**: Federated database không thay đổi các nguồn dữ liệu hiện có, các interface nên giữ nguyên.
- **Data integration**: Federated database có thể tích hợp dữ liệu từ các giao thức, hệ quản trị database khác nhau, v.v.

## Ưu điểm

Dưới đây là một số ưu điểm của federated database:

- Chia sẻ dữ liệu linh hoạt.
- Tính tự chủ giữa các thành phần database.
- Truy cập dữ liệu không đồng nhất theo cách thống nhất.
- Không có sự ràng buộc chặt chẽ giữa ứng dụng và database legacy.

## Nhược điểm

Dưới đây là một số nhược điểm của federated database:

- Thêm phần cứng và độ phức tạp bổ sung.
- Việc join dữ liệu từ hai database rất phức tạp.
- Phụ thuộc vào các nguồn dữ liệu tự chủ.
- Hiệu năng truy vấn và khả năng mở rộng.
# N-tier architecture

N-tier architecture chia một ứng dụng thành các layer logic và tier vật lý. Layer là cách tách biệt trách nhiệm và quản lý sự phụ thuộc. Mỗi layer có một trách nhiệm cụ thể. Một layer cao hơn có thể sử dụng dịch vụ của layer thấp hơn, nhưng không theo chiều ngược lại.

![n-tier-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/n-tier-architecture/n-tier-architecture.png)

Các tier được tách biệt về mặt vật lý, chạy trên các máy riêng. Một tier có thể gọi trực tiếp đến tier khác, hoặc dùng messaging bất đồng bộ. Dù mỗi layer có thể được đặt trên tier riêng, điều đó không bắt buộc. Nhiều layer có thể được đặt trên cùng một tier. Việc tách các tier về mặt vật lý giúp cải thiện khả năng mở rộng và khả năng phục hồi, nhưng đồng thời làm tăng độ trễ do giao tiếp mạng bổ sung.

Kiến trúc N-tier có thể thuộc hai loại:

- Trong kiến trúc closed layer, một layer chỉ có thể gọi trực tiếp đến layer ngay bên dưới.
- Trong kiến trúc open layer, một layer có thể gọi bất kỳ layer nào nằm bên dưới nó.

Kiến trúc closed-layer hạn chế sự phụ thuộc giữa các layer. Tuy nhiên, nó có thể tạo ra lưu lượng mạng không cần thiết, nếu một layer chỉ đơn thuần chuyển tiếp yêu cầu cho layer kế tiếp.

## Các loại kiến trúc N-Tier

Hãy xem một số ví dụ về kiến trúc N-Tier:

### 3-Tier architecture

3-Tier được sử dụng rộng rãi và gồm các layer sau:

- **Presentation layer**: Xử lý tương tác của người dùng với ứng dụng.
- **Business Logic layer**: Nhận dữ liệu từ application layer, kiểm tra tính hợp lệ theo logic nghiệp vụ và chuyển cho data layer.
- **Data Access layer**: Nhận dữ liệu từ business layer và thực hiện các thao tác cần thiết trên database.

### 2-Tier architecture

Trong kiến trúc này, presentation layer chạy trên client và giao tiếp với một data store. Không có business logic layer hay layer trung gian nào giữa client và server.

### Single Tier hoặc 1-Tier architecture

Đây là kiến trúc đơn giản nhất, tương đương với việc chạy ứng dụng trên một máy tính cá nhân. Tất cả các thành phần cần thiết để ứng dụng chạy đều nằm trên một ứng dụng hoặc server duy nhất.

## Ưu điểm

Dưới đây là một số ưu điểm khi sử dụng kiến trúc N-tier:

- Có thể cải thiện availability.
- Bảo mật tốt hơn vì các layer có thể hoạt động như tường lửa.
- Các tier riêng biệt cho phép chúng ta mở rộng từng tier khi cần.
- Cải thiện khả năng bảo trì vì những người khác nhau có thể quản lý các tier khác nhau.

## Nhược điểm

Dưới đây là một số nhược điểm của kiến trúc N-tier:

- Độ phức tạp của toàn hệ thống tăng lên.
- Độ trễ mạng tăng khi số lượng tier tăng.
- Tốn kém vì mỗi tier có chi phí phần cứng riêng.
- Khó quản lý bảo mật mạng.

# Message Brokers

Message broker là phần mềm cho phép các ứng dụng, hệ thống và dịch vụ giao tiếp với nhau và trao đổi thông tin. Message broker làm được điều này bằng cách chuyển đổi thông điệp giữa các giao thức messaging chính thức. Điều này cho phép các dịch vụ phụ thuộc lẫn nhau _"nói chuyện"_ trực tiếp với nhau, ngay cả khi chúng được viết bằng các ngôn ngữ khác nhau hoặc triển khai trên các nền tảng khác nhau.

![message-broker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-brokers/message-broker.png)

Message broker có thể xác thực, lưu trữ, định tuyến và chuyển giao thông điệp đến đúng đích. Chúng đóng vai trò trung gian giữa các ứng dụng khác, cho phép người gửi phát thông điệp mà không cần biết người nhận ở đâu, có đang hoạt động hay không, hoặc có bao nhiêu người nhận. Điều này tạo điều kiện tách rời (decoupling) các tiến trình và dịch vụ trong hệ thống.

## Các mô hình

Message broker cung cấp hai kiểu phân phối thông điệp cơ bản:

- **[Point-to-Point messaging](https://karanpratapsingh.com/courses/system-design/message-queues)**: Đây là kiểu phân phối được dùng trong message queue, với quan hệ một-một giữa người gửi và người nhận thông điệp.
- **[Publish-Subscribe messaging](https://karanpratapsingh.com/courses/system-design/publish-subscribe)**: Trong kiểu phân phối này, thường được gọi là _"pub/sub"_, producer của mỗi thông điệp xuất bản nó lên một topic, và nhiều consumer đăng ký (subscribe) các topic mà họ muốn nhận thông điệp.

_Chúng ta sẽ thảo luận chi tiết các mô hình messaging này trong các bài sau._

## Message broker so với Event streaming

Message broker có thể hỗ trợ hai hoặc nhiều mô hình messaging, bao gồm message queue và pub/sub, trong khi nền tảng event streaming chỉ cung cấp kiểu phân phối kiểu pub/sub. Được thiết kế để làm việc với khối lượng thông điệp lớn, các nền tảng event streaming có khả năng mở rộng sẵn sàng. Chúng có thể sắp xếp các luồng bản ghi thành các danh mục gọi là _topic_ và lưu trữ chúng trong một khoảng thời gian định trước. Tuy nhiên, không giống message broker, nền tảng event streaming không thể đảm bảo việc gửi thông điệp hay theo dõi consumer nào đã nhận thông điệp.

Nền tảng event streaming có khả năng mở rộng cao hơn message broker, nhưng có ít tính năng đảm bảo khả năng chịu lỗi hơn, chẳng hạn như gửi lại thông điệp, cũng như khả năng định tuyến và xếp hàng thông điệp hạn chế hơn.

## Message broker so với Enterprise Service Bus (ESB)

Hạ tầng [Enterprise Service Bus (ESB)](https://karanpratapsingh.com/courses/system-design/enterprise-service-bus) phức tạp, khó tích hợp và tốn kém để bảo trì. Khi có sự cố trong môi trường production, rất khó khắc phục, chúng cũng không dễ mở rộng và việc cập nhật rất rườm rà.

Trong khi đó, message broker là lựa chọn _"nhẹ"_ thay thế cho ESB, cung cấp chức năng tương tự, một cơ chế giao tiếp giữa các service, với chi phí thấp hơn. Chúng rất phù hợp với các kiến trúc [microservices](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices), vốn trở nên phổ biến hơn khi ESB không còn được ưa chuộng.

## Ví dụ

Dưới đây là một số message broker thường được sử dụng:

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)

# Message Queues

Message queue là một hình thức giao tiếp giữa các service nhằm hỗ trợ giao tiếp bất đồng bộ. Nó nhận thông điệp từ producer một cách bất đồng bộ và gửi chúng đến consumer.

Queue được dùng để quản lý hiệu quả các yêu cầu trong hệ thống phân tán quy mô lớn. Trong các hệ thống nhỏ với tải xử lý tối thiểu và database nhỏ, việc ghi có thể nhanh một cách có thể dự đoán. Tuy nhiên, trong các hệ thống phức tạp và lớn hơn, thao tác ghi có thể mất một khoảng thời gian gần như không xác định.

![message-queue](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-queues/message-queue.png)

## Cách hoạt động

Thông điệp được lưu trong queue cho đến khi chúng được xử lý và xóa đi. Mỗi thông điệp chỉ được xử lý một lần bởi một consumer duy nhất. Cách hoạt động như sau:

- Producer đưa một job vào queue, sau đó thông báo cho người dùng về trạng thái của job.
- Consumer lấy job từ queue, xử lý nó, rồi báo hiệu rằng job đã hoàn thành.

## Ưu điểm

Hãy thảo luận một số ưu điểm khi dùng message queue:

- **Scalability**: Message queue giúp chúng ta mở rộng đúng nơi cần thiết. Khi khối lượng công việc đạt đỉnh, nhiều instance của ứng dụng có thể đưa tất cả yêu cầu vào queue mà không có nguy cơ xung đột.
- **Decoupling**: Message queue loại bỏ các phụ thuộc giữa các thành phần và giúp đơn giản hóa đáng kể việc triển khai các ứng dụng tách rời.
- **Performance**: Message queue cho phép giao tiếp bất đồng bộ, nghĩa là các endpoint sản xuất và tiêu thụ thông điệp tương tác với queue, chứ không phải với nhau. Producer có thể thêm yêu cầu vào queue mà không cần chờ chúng được xử lý.
- **Reliability**: Queue làm cho dữ liệu của chúng ta được lưu bền vững và giảm các lỗi xảy ra khi các phần khác nhau của hệ thống ngừng hoạt động.

## Tính năng

Bây giờ, hãy thảo luận một số tính năng mong muốn của message queue:

### Push hoặc Pull Delivery

Hầu hết message queue cung cấp cả tùy chọn push và pull để nhận thông điệp. Pull nghĩa là liên tục truy vấn queue để tìm thông điệp mới. Push nghĩa là consumer được thông báo khi có thông điệp sẵn sàng. Chúng ta cũng có thể dùng long-polling để cho phép pull chờ trong một khoảng thời gian xác định để thông điệp mới đến.

### Hàng đợi FIFO (First-In-First-Out)

Trong các queue này, mục cũ nhất (hoặc đầu tiên), đôi khi được gọi là _"head"_ của queue, sẽ được xử lý trước.

### Schedule hoặc Delay Delivery

Nhiều message queue hỗ trợ đặt thời điểm gửi cụ thể cho một thông điệp. Nếu cần một độ trễ chung cho tất cả thông điệp, chúng ta có thể thiết lập một delay queue.

### At-Least-Once Delivery

Message queue có thể lưu nhiều bản sao của thông điệp để đảm bảo dự phòng và high availability, và gửi lại thông điệp khi có lỗi giao tiếp hoặc lỗi khác để đảm bảo thông điệp được gửi ít nhất một lần.

### Exactly-Once Delivery

Khi không thể chấp nhận trùng lặp, các message queue FIFO (first-in-first-out) sẽ đảm bảo mỗi thông điệp được gửi đúng một lần (và chỉ một lần) bằng cách tự động lọc bỏ các bản trùng.

### Dead-letter Queues

Dead-letter queue là queue mà các queue khác có thể gửi đến những thông điệp không thể xử lý thành công. Điều này giúp dễ dàng tách chúng ra để kiểm tra thêm mà không làm nghẽn việc xử lý queue hoặc tốn chu kỳ CPU cho một thông điệp có thể sẽ không bao giờ được consume thành công.

### Ordering

Hầu hết message queue cung cấp thứ tự theo nỗ lực tốt nhất (best-effort ordering), đảm bảo thông điệp nhìn chung được gửi theo đúng thứ tự gửi và mỗi thông điệp được gửi ít nhất một lần.

### Poison-pill Messages

Poison pill là các thông điệp đặc biệt có thể nhận được nhưng không thể xử lý. Đây là cơ chế dùng để báo cho consumer kết thúc công việc để không còn chờ đầu vào mới, tương tự như đóng một socket trong mô hình client/server.

### Security

Message queue sẽ xác thực các ứng dụng cố gắng truy cập queue, điều này cho phép chúng ta mã hóa thông điệp khi truyền qua mạng cũng như trong chính queue.

### Task Queues

Task queue nhận các tác vụ và dữ liệu liên quan, thực thi chúng, rồi chuyển giao kết quả. Chúng có thể hỗ trợ lập lịch và được dùng để chạy các công việc tốn tài nguyên tính toán ở chế độ nền.

## Backpressure

Nếu queue bắt đầu tăng đáng kể, kích thước queue có thể vượt quá bộ nhớ, dẫn đến cache miss, đọc đĩa và thậm chí hiệu năng chậm hơn. Backpressure có thể giúp bằng cách giới hạn kích thước queue, nhờ đó duy trì tốc độ thông lượng cao và thời gian phản hồi tốt cho các job đã có trong queue. Khi queue đầy, client sẽ nhận được trạng thái server busy hoặc mã HTTP 503 và thử lại sau. Client có thể thử lại yêu cầu vào thời điểm sau, có thể dùng chiến lược [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff).

## Ví dụ

Sau đây là một số message queue được sử dụng rộng rãi:

- [Amazon SQS](https://aws.amazon.com/sqs)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)
- [ZeroMQ](https://zeromq.org)

# Publish-Subscribe

Tương tự message queue, publish-subscribe cũng là một hình thức giao tiếp giữa các service nhằm hỗ trợ giao tiếp bất đồng bộ. Trong mô hình pub/sub, bất kỳ thông điệp nào được xuất bản lên một topic sẽ ngay lập tức được đẩy (push) đến tất cả subscriber của topic đó.

![publish-subscribe](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/publish-subscribe/publish-subscribe.png)

Các subscriber của một topic thường thực hiện các chức năng khác nhau và mỗi subscriber có thể làm điều gì đó khác nhau với thông điệp, song song với nhau. Publisher không cần biết ai đang sử dụng thông tin mà nó phát đi, và subscriber cũng không cần biết thông điệp đến từ đâu. Kiểu messaging này khác với message queue, nơi thành phần gửi thông điệp thường biết đích đến mà nó gửi tới.

## Cách hoạt động

Khác với message queue, vốn gom thông điệp lại cho đến khi chúng được lấy về, message topic truyền thông điệp với ít hoặc không có queuing và đẩy chúng ra ngay lập tức đến tất cả subscriber. Cách hoạt động như sau:

- Message topic cung cấp một cơ chế nhẹ để phát thông báo sự kiện bất đồng bộ, cùng các endpoint cho phép các thành phần phần mềm kết nối vào topic để gửi và nhận thông điệp.
- Để phát một thông điệp, một thành phần gọi là _publisher_ chỉ cần đẩy thông điệp vào topic.
- Tất cả các thành phần đăng ký vào topic (gọi là _subscriber_) sẽ nhận mọi thông điệp đã được phát.

## Ưu điểm

Hãy thảo luận một số ưu điểm khi dùng publish-subscribe:

- **Eliminate Polling**: Message topic cho phép gửi theo kiểu push tức thời, loại bỏ nhu cầu consumer phải định kỳ kiểm tra hoặc _"poll"_ để tìm thông tin và cập nhật mới. Điều này giúp thời gian phản hồi nhanh hơn và giảm độ trễ gửi, đặc biệt có vấn đề trong các hệ thống không thể chịu được sự chậm trễ.
- **Dynamic Targeting**: Pub/Sub giúp việc khám phá service dễ dàng, tự nhiên và ít lỗi hơn. Thay vì duy trì danh sách các peer mà ứng dụng có thể gửi thông điệp đến, publisher chỉ cần đăng thông điệp lên một topic. Sau đó, bất kỳ bên quan tâm nào cũng có thể đăng ký endpoint của mình vào topic và bắt đầu nhận các thông điệp này. Subscriber có thể thay đổi, nâng cấp, nhân bản hoặc biến mất và hệ thống sẽ tự điều chỉnh động.
- **Decoupled and Independent Scaling**: Publisher và subscriber được tách rời và hoạt động độc lập với nhau, cho phép chúng ta phát triển và mở rộng từng bên một cách độc lập.
- **Simplify Communication**: Mô hình Publish-Subscribe giảm độ phức tạp bằng cách loại bỏ tất cả các kết nối point-to-point, thay bằng một kết nối duy nhất đến một message topic, nơi quản lý các subscription và quyết định thông điệp nào được gửi đến endpoint nào.

## Tính năng

Bây giờ, hãy thảo luận một số tính năng mong muốn của publish-subscribe:

### Push Delivery

Pub/Sub messaging đẩy ngay lập tức các thông báo sự kiện bất đồng bộ khi thông điệp được xuất bản lên message topic. Subscriber được thông báo khi có thông điệp sẵn sàng.

### Nhiều giao thức gửi (Multiple Delivery Protocols)

Trong mô hình Publish-Subscribe, topic thường có thể kết nối đến nhiều loại endpoint, chẳng hạn như message queue, serverless function, HTTP server, v.v.

### Fanout

Tình huống này xảy ra khi một thông điệp được gửi đến một topic rồi được nhân bản và đẩy đến nhiều endpoint. Fanout cung cấp các thông báo sự kiện bất đồng bộ, từ đó cho phép xử lý song song.

### Filtering

Tính năng này cho phép subscriber tạo một chính sách lọc thông điệp để chỉ nhận các thông báo mà họ quan tâm, thay vì nhận mọi thông điệp được đăng lên topic.

### Durability

Các dịch vụ messaging pub/sub thường cung cấp độ bền vững rất cao và đảm bảo gửi ít nhất một lần, bằng cách lưu các bản sao của cùng một thông điệp trên nhiều server.

### Security

Message topic xác thực các ứng dụng cố gắng xuất bản nội dung, điều này cho phép chúng ta sử dụng các endpoint được mã hóa và mã hóa thông điệp khi truyền qua mạng.

## Ví dụ

Dưới đây là một số công nghệ publish-subscribe thường được sử dụng:

- [Amazon SNS](https://aws.amazon.com/sns)
- [Google Pub/Sub](https://cloud.google.com/pubsub)

# Enterprise Service Bus (ESB)

Enterprise Service Bus (ESB) là một kiến trúc trong đó một thành phần phần mềm tập trung thực hiện việc tích hợp giữa các ứng dụng. Nó thực hiện chuyển đổi mô hình dữ liệu, xử lý kết nối, định tuyến thông điệp, chuyển đổi giao thức truyền thông, và có khả năng quản lý việc kết hợp nhiều yêu cầu. ESB có thể cung cấp các tích hợp và chuyển đổi này dưới dạng một service interface để các ứng dụng mới tái sử dụng.

![enterprise-service-bus](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/enterprise-service-bus/enterprise-service-bus.png)

## Ưu điểm

Về lý thuyết, một ESB tập trung có tiềm năng chuẩn hóa và đơn giản hóa đáng kể việc giao tiếp, nhắn tin và tích hợp giữa các service trong toàn doanh nghiệp. Dưới đây là một số ưu điểm khi sử dụng ESB:

- **Improved developer productivity**: Cho phép lập trình viên đưa công nghệ mới vào một phần của ứng dụng mà không cần chạm vào phần còn lại.
- **Simpler, more cost-effective scalability**: Các thành phần có thể được mở rộng độc lập với nhau.
- **Greater resilience**: Lỗi của một thành phần không ảnh hưởng đến các thành phần khác, và mỗi microservice có thể tuân theo yêu cầu availability riêng mà không gây rủi ro cho availability của các thành phần khác trong hệ thống.

## Nhược điểm

Trong khi ESB được triển khai thành công ở nhiều tổ chức, ở nhiều tổ chức khác ESB lại bị coi là một điểm nghẽn. Dưới đây là một số nhược điểm khi sử dụng ESB:
- Thay đổi hoặc nâng cấp một integration có thể làm mất ổn định các integration khác đang dùng cùng integration đó.
- Một điểm lỗi duy nhất có thể làm sập toàn bộ giao tiếp.
- Các bản cập nhật ESB thường ảnh hưởng đến các integration hiện có, nên mỗi lần cập nhật đều cần kiểm thử đáng kể.
- ESB được quản lý tập trung, điều này làm cho việc hợp tác giữa các team trở nên khó khăn.
- Độ phức tạp cấu hình và bảo trì cao.

## Ví dụ

Dưới đây là một số công nghệ Enterprise Service Bus (ESB) được sử dụng rộng rãi:

- [Azure Service Bus](https://azure.microsoft.com/en-in/services/service-bus)
- [IBM App Connect](https://www.ibm.com/in-en/cloud/app-connect)
- [Apache Camel](https://camel.apache.org)
- [Fuse ESB](https://www.redhat.com/en/technologies/jboss-middleware/fuse)

# Monoliths và Microservices

## Monoliths

Monolith là một ứng dụng độc lập, khép kín. Nó được xây dựng như một khối duy nhất và chịu trách nhiệm không chỉ cho một tác vụ cụ thể, mà có thể thực hiện mọi bước cần thiết để đáp ứng một nhu cầu nghiệp vụ.

![monolith](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/monolith.png)

### Ưu điểm

Dưới đây là một số ưu điểm của monolith:

- Đơn giản để phát triển hoặc debug.
- Giao tiếp nhanh và đáng tin cậy.
- Dễ giám sát và kiểm thử.
- Hỗ trợ giao dịch ACID.

### Nhược điểm

Một số nhược điểm phổ biến của monolith là:

- Bảo trì trở nên khó khăn khi codebase phát triển.
- Ứng dụng được ghép nối chặt (tightly coupled), khó mở rộng.
- Buộc phải cam kết với một technology stack cụ thể.
- Mỗi lần cập nhật, toàn bộ ứng dụng phải được triển khai lại.
- Độ tin cậy giảm vì một lỗi nhỏ cũng có thể làm sập toàn bộ hệ thống.
- Khó mở rộng hoặc áp dụng công nghệ mới.

## Modular Monoliths

Modular Monolith là cách tiếp cận trong đó chúng ta xây dựng và triển khai một ứng dụng duy nhất (đó là phần _Monolith_), nhưng cấu trúc code thành các module độc lập cho từng tính năng cần có trong ứng dụng.

Cách tiếp cận này giảm sự phụ thuộc của một module theo cách mà chúng ta có thể nâng cấp hoặc thay đổi một module mà không ảnh hưởng đến các module khác. Khi làm đúng, điều này có thể rất có lợi về lâu dài vì nó giảm độ phức tạp đi kèm với việc bảo trì một monolith khi hệ thống phát triển.

## Microservices

Kiến trúc microservices bao gồm một tập hợp các service nhỏ, tự chủ, trong đó mỗi service là khép kín và nên triển khai một năng lực nghiệp vụ duy nhất trong một bounded context. Bounded context là sự phân chia tự nhiên của logic nghiệp vụ, tạo ra một ranh giới rõ ràng trong đó một domain model tồn tại.

![microservices](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/microservices.png)

Mỗi service có một codebase riêng, có thể được quản lý bởi một nhóm phát triển nhỏ. Các service có thể được triển khai độc lập, và một team có thể cập nhật một service hiện có mà không cần build và triển khai lại toàn bộ ứng dụng.

Các service chịu trách nhiệm lưu trữ dữ liệu hoặc trạng thái bên ngoài của chính chúng (database cho mỗi service). Điều này khác với mô hình truyền thống, trong đó một data layer riêng xử lý việc lưu trữ dữ liệu.

### Đặc điểm

Kiểu kiến trúc microservices có các đặc điểm sau:

- **Loosely coupled**: Các service nên được ghép nối lỏng lẻo để có thể được triển khai và mở rộng độc lập. Điều này dẫn đến việc phi tập trung hóa các team phát triển, từ đó cho phép họ phát triển và triển khai nhanh hơn với ít ràng buộc và phụ thuộc vận hành hơn.
- **Small but focused**: Vấn đề nằm ở phạm vi và trách nhiệm chứ không phải kích thước; một service nên tập trung vào một vấn đề cụ thể. Về cơ bản, _"nó làm một việc và làm thật tốt"_. Lý tưởng nhất là chúng có thể độc lập với kiến trúc nền tảng.
- **Built for businesses**: Kiến trúc microservices thường được tổ chức xoay quanh các năng lực và ưu tiên nghiệp vụ.
- **Resilience & Fault tolerance**: Các service nên được thiết kế sao cho vẫn hoạt động khi có lỗi hoặc sự cố. Trong môi trường có các service triển khai độc lập, khả năng chịu lỗi là quan trọng nhất.
- **Highly maintainable**: Service nên dễ bảo trì và kiểm thử, vì những service không thể bảo trì sẽ bị viết lại.

### Ưu điểm

Dưới đây là một số ưu điểm của kiến trúc microservices:

- Các service được ghép nối lỏng lẻo.
- Các service có thể được triển khai độc lập.
- Rất linh hoạt cho nhiều team phát triển.
- Cải thiện khả năng chịu lỗi và cách ly dữ liệu.
- Khả năng mở rộng tốt hơn vì mỗi service có thể được mở rộng độc lập.
- Không bị ràng buộc lâu dài với một technology stack cụ thể.

### Nhược điểm

Kiến trúc microservices mang đến những thách thức riêng:

- Độ phức tạp của hệ thống phân tán.
- Kiểm thử khó hơn.
- Tốn kém để bảo trì (server, database riêng lẻ, v.v.).
- Giao tiếp giữa các service có những thách thức riêng.
- Tính toàn vẹn và nhất quán dữ liệu.
- Tắc nghẽn mạng và độ trễ.

### Các thực hành tốt nhất

Hãy thảo luận một số thực hành tốt nhất cho microservices:

- Thiết kế service xoay quanh domain nghiệp vụ.
- Các service nên có loose coupling và high functional cohesion.
- Cô lập lỗi và sử dụng các chiến lược resiliency để ngăn lỗi trong một service lan sang các service khác.
- Các service chỉ nên giao tiếp qua các API được thiết kế tốt. Tránh làm rò rỉ chi tiết triển khai.
- Lưu trữ dữ liệu nên là riêng tư đối với service sở hữu dữ liệu đó.
- Tránh ghép nối giữa các service. Nguyên nhân gây ghép nối bao gồm schema database dùng chung và các giao thức giao tiếp cứng nhắc.
- Phi tập trung hóa mọi thứ. Từng team chịu trách nhiệm thiết kế và xây dựng service. Tránh chia sẻ code hoặc data schema.
- Fail fast bằng cách sử dụng [circuit breaker](https://karanpratapsingh.com/courses/system-design/circuit-breaker) để đạt khả năng chịu lỗi.
- Đảm bảo các thay đổi API tương thích ngược (backward compatible).

### Các cạm bẫy

Dưới đây là một số cạm bẫy phổ biến của kiến trúc microservices:

- Ranh giới service không dựa trên domain nghiệp vụ.
- Đánh giá thấp độ khó khi xây dựng một hệ thống phân tán.
- Database dùng chung hoặc các dependency chung giữa các service.
- Thiếu sự đồng bộ với nghiệp vụ.
- Thiếu quyền sở hữu rõ ràng.
- Thiếu idempotency.
- Cố gắng làm mọi thứ [ACID thay vì BASE](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models).
- Thiếu thiết kế cho khả năng chịu lỗi có thể dẫn đến lỗi lan truyền (cascading failure).

## Cẩn thận với distributed monolith

Distributed Monolith là một hệ thống trông giống kiến trúc microservices nhưng bên trong lại được ghép nối chặt chẽ như một ứng dụng monolithic. Áp dụng kiến trúc microservices mang lại nhiều lợi thế. Nhưng khi xây dựng, rất có khả năng chúng ta sẽ kết thúc với một distributed monolith.

Các microservices của chúng ta chỉ là một distributed monolith nếu bất kỳ điều nào sau đây đúng:

- Yêu cầu giao tiếp độ trễ thấp.
- Các service không dễ mở rộng.
- Có sự phụ thuộc giữa các service.
- Cùng chia sẻ các tài nguyên như database.
- Hệ thống bị ghép nối chặt chẽ.

Một trong những lý do chính để xây dựng ứng dụng bằng kiến trúc microservices là để có khả năng mở rộng. Do đó, microservices nên có các service được ghép nối lỏng lẻo để mỗi service có thể độc lập. Kiến trúc distributed monolith làm mất điều này và khiến hầu hết các thành phần phụ thuộc lẫn nhau, làm tăng độ phức tạp của thiết kế.

## Microservices so với Service-oriented architecture (SOA)

Bạn có thể đã thấy _Service-oriented architecture (SOA)_ được nhắc đến trên internet, thậm chí đôi khi được dùng thay thế cho microservices, nhưng chúng khác nhau và điểm khác biệt chính giữa hai cách tiếp cận nằm ở _phạm vi_.

Service-oriented architecture (SOA) định nghĩa một cách làm cho các thành phần phần mềm có thể tái sử dụng thông qua các service interface. Các interface này sử dụng các tiêu chuẩn giao tiếp chung và tập trung vào việc tối đa hóa khả năng tái sử dụng service của ứng dụng, trong khi microservices được xây dựng như một tập hợp các đơn vị service nhỏ nhất, độc lập, tập trung vào sự tự chủ của team và việc tách rời.

## Tại sao bạn không cần microservices

![architecture-range](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/architecture-range.png)

Vậy bạn có thể đang tự hỏi, monolith có vẻ là ý tưởng tồi ngay từ đầu, tại sao lại có người dùng nó?

Tùy thuộc vào tình huống. Mỗi cách tiếp cận đều có ưu và nhược điểm riêng, nhưng khuyến nghị là nên bắt đầu với monolith khi xây dựng một hệ thống mới. Điều quan trọng cần hiểu là microservices không phải là viên đạn bạc (silver bullet), thay vào đó, chúng giải quyết một vấn đề về tổ chức. Kiến trúc microservices liên quan đến ưu tiên tổ chức và team của bạn nhiều không kém so với công nghệ.

Trước khi quyết định chuyển sang kiến trúc microservices, bạn cần tự hỏi những câu như:

- _"Team có quá lớn để làm việc hiệu quả trên một codebase chung không?"_
- _"Các team có đang bị chặn bởi các team khác không?"_
- _"Microservices có mang lại giá trị kinh doanh rõ ràng cho chúng ta không?"_
- _"Doanh nghiệp của tôi đã đủ trưởng thành để sử dụng microservices chưa?"_
- _"Kiến trúc hiện tại có đang hạn chế chúng ta bởi chi phí giao tiếp không?"_

Nếu ứng dụng của bạn không cần được chia nhỏ thành microservices, bạn không cần đến nó. Không có sự bắt buộc tuyệt đối nào rằng mọi ứng dụng đều phải được chia thành microservices.

Chúng ta thường lấy cảm hứng từ các công ty như Netflix và cách họ sử dụng microservices, nhưng lại bỏ qua thực tế rằng chúng ta không phải là Netflix. Họ đã trải qua rất nhiều vòng lặp và mô hình trước khi có một giải pháp sẵn sàng cho thị trường, và kiến trúc này trở nên phù hợp với họ khi họ xác định và giải quyết được vấn đề mà họ đang nhắm tới.

Đó là lý do tại sao điều quan trọng là phải hiểu sâu xem doanh nghiệp của bạn _thực sự_ có cần microservices hay không. Điều tôi muốn nói là microservices là giải pháp cho các vấn đề phức tạp, và nếu doanh nghiệp của bạn không có vấn đề phức tạp, bạn không cần chúng.

# Event-Driven Architecture (EDA)

Event-Driven Architecture (EDA) là việc sử dụng event như một cách để giao tiếp trong một hệ thống. Thông thường, nó tận dụng message broker để phát và tiêu thụ event một cách bất đồng bộ. Publisher không biết ai đang tiêu thụ một event và các consumer không biết về nhau. Event-Driven Architecture đơn giản là một cách đạt được sự ghép nối lỏng lẻo giữa các service trong một hệ thống.

## Event là gì?

Event là một điểm dữ liệu đại diện cho sự thay đổi trạng thái trong một hệ thống. Nó không quy định điều gì nên xảy ra và sự thay đổi nên sửa đổi hệ thống như thế nào, nó chỉ thông báo cho hệ thống về một sự thay đổi trạng thái cụ thể. Khi người dùng thực hiện một hành động, họ kích hoạt một event.

## Các thành phần

Kiến trúc hướng sự kiện có ba thành phần chính:

- **Event producers**: Phát một event đến router.
- **Event routers**: Lọc và đẩy các event đến consumer.
- **Event consumers**: Sử dụng event để phản ánh các thay đổi trong hệ thống.

![event-driven-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-driven-architecture/event-driven-architecture.png)

_Lưu ý: Các chấm trong sơ đồ biểu diễn các event khác nhau trong hệ thống._

## Các mẫu thiết kế (Patterns)

Có nhiều cách để triển khai kiến trúc hướng sự kiện, và phương pháp nào được dùng phụ thuộc vào trường hợp sử dụng, nhưng dưới đây là một số ví dụ phổ biến:

- [Sagas](https://karanpratapsingh.com/courses/system-design/distributed-transactions#sagas)
- [Publish-Subscribe](https://karanpratapsingh.com/courses/system-design/publish-subscribe)
- [Event Sourcing](https://karanpratapsingh.com/courses/system-design/event-sourcing)
- [Command and Query Responsibility Segregation (CQRS)](https://karanpratapsingh.com/courses/system-design/command-and-query-responsibility-segregation)

_Lưu ý: Mỗi phương pháp này được thảo luận riêng._

## Ưu điểm

Hãy thảo luận một số ưu điểm:

- Producer và consumer được tách rời.
- Khả năng mở rộng cao và phân tán.
- Dễ dàng thêm consumer mới.
- Cải thiện tính linh hoạt (agility).

## Thách thức

Dưới đây là một số thách thức của kiến trúc hướng sự kiện:

- Đảm bảo việc gửi (guaranteed delivery).
- Xử lý lỗi khó khăn.
- Hệ thống hướng sự kiện nói chung rất phức tạp.
- Xử lý event đúng một lần (exactly once) và theo đúng thứ tự.

## Các trường hợp sử dụng

Dưới đây là một số trường hợp sử dụng phổ biến mà kiến trúc hướng sự kiện mang lại lợi ích:

- Metadata và metrics.
- Log máy chủ và log bảo mật.
- Tích hợp các hệ thống không đồng nhất.
- Fanout và xử lý song song.

## Ví dụ

Dưới đây là một số công nghệ được sử dụng rộng rãi để triển khai kiến trúc hướng sự kiện:

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [Amazon EventBridge](https://aws.amazon.com/eventbridge)
- [Amazon SNS](https://aws.amazon.com/sns)
- [Google PubSub](https://cloud.google.com/pubsub)

# Event Sourcing

Thay vì chỉ lưu trạng thái hiện tại của dữ liệu trong một domain, hãy dùng một store chỉ-thêm-vào (append-only) để ghi lại toàn bộ chuỗi hành động đã thực hiện trên dữ liệu đó. Store này đóng vai trò là system of record và có thể được dùng để tái tạo (materialize) các đối tượng domain.

![event-sourcing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-sourcing/event-sourcing.png)

Điều này có thể đơn giản hóa các tác vụ trong những domain phức tạp, bằng cách tránh nhu cầu đồng bộ hóa data model với domain nghiệp vụ, đồng thời cải thiện hiệu năng, khả năng mở rộng và khả năng phản hồi. Nó cũng có thể đảm bảo tính nhất quán cho dữ liệu giao dịch, và duy trì đầy đủ audit trail và lịch sử, giúp cho phép các hành động bù trừ (compensating action).

## Event sourcing so với Event-Driven Architecture (EDA)

Event sourcing thường xuyên bị nhầm lẫn với [Event-driven Architecture (EDA)](https://karanpratapsingh.com/courses/system-design/event-driven-architecture). Event-driven architecture là việc sử dụng event để giao tiếp giữa các ranh giới service. Thông thường, nó tận dụng message broker để phát và tiêu thụ event một cách bất đồng bộ giữa các ranh giới khác.

Còn event sourcing là việc dùng event như trạng thái, một cách tiếp cận khác để lưu trữ dữ liệu. Thay vì lưu trạng thái hiện tại, chúng ta sẽ lưu các event. Ngoài ra, event sourcing là một trong số nhiều mẫu thiết kế để triển khai kiến trúc hướng sự kiện.

## Ưu điểm

Hãy thảo luận một số ưu điểm khi dùng event sourcing:

- Rất phù hợp cho báo cáo dữ liệu thời gian thực.
- Tuyệt vời về khả năng an toàn khi lỗi (fail-safety), dữ liệu có thể được tái tạo từ event store.
- Cực kỳ linh hoạt, có thể lưu bất kỳ loại thông điệp nào.
- Là cách ưa thích để đạt được chức năng audit log cho các hệ thống yêu cầu tuân thủ cao.

## Nhược điểm

Dưới đây là các nhược điểm của event sourcing:

- Yêu cầu hạ tầng mạng cực kỳ hiệu quả.
- Cần một cách đáng tin cậy để kiểm soát định dạng thông điệp, chẳng hạn như schema registry.
- Các event khác nhau sẽ chứa các payload khác nhau.

# Command and Query Responsibility Segregation (CQRS)

Command Query Responsibility Segregation (CQRS) là một mẫu kiến trúc chia các hành động của hệ thống thành command và query. Mẫu này lần đầu được mô tả bởi [Greg Young](https://twitter.com/gregyoung).

Trong CQRS, _command_ là một chỉ thị, một mệnh lệnh để thực hiện một tác vụ cụ thể. Nó thể hiện ý định thay đổi một thứ gì đó và không trả về giá trị, chỉ trả về dấu hiệu thành công hoặc thất bại. Còn _query_ là yêu cầu lấy thông tin, không làm thay đổi trạng thái hệ thống hoặc gây ra bất kỳ tác dụng phụ nào.

![command-and-query-responsibility-segregation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/command-and-query-responsibility-segregation/command-and-query-responsibility-segregation.png)

Nguyên tắc cốt lõi của CQRS là tách biệt command và query. Chúng đảm nhận những vai trò về cơ bản khác nhau trong hệ thống, và việc tách chúng ra có nghĩa là mỗi bên có thể được tối ưu hóa khi cần, điều mà các hệ thống phân tán thực sự có thể hưởng lợi.

## CQRS với Event Sourcing

Mẫu CQRS thường được dùng cùng với mẫu Event Sourcing. Các hệ thống dựa trên CQRS sử dụng các model dữ liệu đọc và ghi tách biệt, mỗi model được điều chỉnh cho các tác vụ liên quan và thường nằm trong các store tách biệt về mặt vật lý.

Khi dùng cùng với mẫu Event Sourcing, store chứa các event là write model và là nguồn thông tin chính thức. Read model của hệ thống CQRS cung cấp các materialized view của dữ liệu, thường ở dạng các view được denormalize cao.

## Ưu điểm

Hãy thảo luận một số ưu điểm của CQRS:

- Cho phép mở rộng độc lập khối lượng công việc đọc và ghi.
- Dễ mở rộng, tối ưu hóa và thay đổi kiến trúc hơn.
- Gần với logic nghiệp vụ hơn nhờ ghép nối lỏng lẻo.
- Ứng dụng có thể tránh các join phức tạp khi truy vấn.
- Ranh giới rõ ràng giữa các hành vi của hệ thống.

## Nhược điểm

Dưới đây là một số nhược điểm của CQRS:

- Thiết kế ứng dụng phức tạp hơn.
- Có thể xảy ra lỗi thông điệp hoặc thông điệp trùng lặp.
- Xử lý nhất quán cuối cùng (eventual consistency) là một thách thức.
- Tăng nỗ lực bảo trì hệ thống.

## Trường hợp sử dụng

Dưới đây là một số tình huống mà CQRS sẽ hữu ích:

- Hiệu năng đọc dữ liệu cần được tinh chỉnh riêng biệt với hiệu năng ghi dữ liệu.
- Hệ thống dự kiến sẽ phát triển theo thời gian và có thể chứa nhiều phiên bản của model, hoặc nơi các quy tắc nghiệp vụ thay đổi thường xuyên.
- Tích hợp với các hệ thống khác, đặc biệt khi kết hợp với event sourcing, nơi lỗi tạm thời của một subsystem không nên ảnh hưởng đến tính khả dụng của các subsystem khác.
- Bảo mật tốt hơn, đảm bảo chỉ những domain entity phù hợp mới được ghi dữ liệu.

# API Gateway

API Gateway là một công cụ quản lý API nằm giữa client và tập hợp các backend service. Nó là một điểm truy cập duy nhất vào hệ thống, che giấu kiến trúc nội bộ của hệ thống và cung cấp một API được điều chỉnh cho từng client. Nó cũng có các trách nhiệm khác như xác thực, giám sát, cân bằng tải, caching, throttling, logging, v.v.

![api-gateway](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/api-gateway.png)

## Tại sao chúng ta cần API Gateway?

Mức độ chi tiết (granularity) của các API do microservices cung cấp thường khác với những gì client cần. Microservices thường cung cấp các API chi tiết nhỏ, nghĩa là client phải tương tác với nhiều service. Do đó, API gateway có thể cung cấp một điểm truy cập duy nhất cho mọi client, kèm theo một số tính năng bổ sung và khả năng quản lý tốt hơn.

## Tính năng

Dưới đây là một số tính năng mong muốn của API Gateway:

- Authentication và Authorization
- [Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery)
- [Reverse Proxy](https://karanpratapsingh.com/courses/system-design/proxy#reverse-proxy)
- [Caching](https://karanpratapsingh.com/courses/system-design/caching)
- Security
- Retry và [Circuit breaking](https://karanpratapsingh.com/courses/system-design/circuit-breaker)
- [Load balancing](https://karanpratapsingh.com/courses/system-design/load-balancing)
- Logging, Tracing
- API composition
- [Rate limiting](https://karanpratapsingh.com/courses/system-design/rate-limiting) và throttling
- Versioning
- Routing
- IP whitelisting hoặc blacklisting

## Ưu điểm

Hãy xem một số ưu điểm khi dùng API Gateway:

- Đóng gói cấu trúc nội bộ của API.
- Cung cấp góc nhìn tập trung về API.
- Đơn giản hóa code phía client.
- Giám sát, phân tích, tracing và các tính năng tương tự.

## Nhược điểm

Dưới đây là một số nhược điểm có thể có của API Gateway:

- Có khả năng là một điểm lỗi duy nhất (single point of failure).
- Có thể ảnh hưởng đến hiệu năng.
- Có thể trở thành điểm nghẽn nếu không được mở rộng đúng cách.
- Cấu hình có thể khó khăn.

## Mẫu Backend For Frontend (BFF)

Trong mẫu Backend For Frontend (BFF), chúng ta tạo các backend service riêng biệt để phục vụ những ứng dụng hoặc giao diện frontend cụ thể. Mẫu này hữu ích khi chúng ta muốn tránh việc tùy biến một backend duy nhất cho nhiều giao diện khác nhau. Mẫu này lần đầu được mô tả bởi [Sam Newman](https://samnewman.io).

Ngoài ra, đôi khi dữ liệu do microservices trả về cho frontend không đúng định dạng hoặc không được lọc theo đúng nhu cầu của frontend. Để giải quyết vấn đề này, frontend phải có logic để định dạng lại dữ liệu, do đó, chúng ta có thể dùng BFF để chuyển một phần logic đó sang tầng trung gian.

![backend-for-frontend](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/backend-for-frontend.png)

Chức năng chính của mẫu backend for frontend là lấy dữ liệu cần thiết từ service phù hợp, định dạng dữ liệu và gửi nó đến frontend.

_[GraphQL](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#graphql) hoạt động rất tốt như một backend for frontend (BFF)._

### Khi nào nên dùng mẫu này?

Chúng ta nên cân nhắc dùng mẫu Backend For Frontend (BFF) khi:

- Một backend service dùng chung hoặc đa dụng cần được duy trì với chi phí phát triển đáng kể.
- Chúng ta muốn tối ưu backend theo yêu cầu của một client cụ thể.
- Các tùy chỉnh được thực hiện trên một backend đa dụng để phục vụ nhiều giao diện.

## Ví dụ

Sau đây là một số công nghệ gateway được sử dụng rộng rãi:

- [Amazon API Gateway](https://aws.amazon.com/api-gateway)
- [Apigee API Gateway](https://cloud.google.com/apigee)
- [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management)
- [Kong API Gateway](https://konghq.com/kong)

# REST, GraphQL, gRPC

Thiết kế API tốt luôn là một phần quan trọng của bất kỳ hệ thống nào. Nhưng việc chọn đúng công nghệ API cũng quan trọng không kém. Vì vậy, trong bài này, chúng ta sẽ thảo luận ngắn gọn về các công nghệ API khác nhau như REST, GraphQL và gRPC.

## API là gì?

Trước khi đi vào các công nghệ API, hãy cùng hiểu API là gì.

API là viết tắt của Application Programming Interface. Đây là tập hợp các định nghĩa và giao thức để xây dựng và tích hợp phần mềm ứng dụng. Đôi khi nó được gọi là một hợp đồng (contract) giữa bên cung cấp thông tin và bên sử dụng thông tin, thiết lập nội dung cần có từ phía producer và nội dung cần có từ phía consumer.

Nói cách khác, nếu bạn muốn tương tác với một máy tính hoặc hệ thống để lấy thông tin hoặc thực hiện một chức năng, API giúp bạn truyền đạt những gì bạn muốn cho hệ thống đó để nó hiểu và hoàn thành yêu cầu.

## REST

[REST API](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (còn gọi là RESTful API) là một application programming interface tuân theo các ràng buộc của kiến trúc REST và cho phép tương tác với các web service RESTful. REST là viết tắt của Representational State Transfer và được [Roy Fielding](https://roy.gbiv.com) giới thiệu lần đầu vào năm 2000.

_Trong REST API, đơn vị cơ bản là một resource._

### Khái niệm

Hãy thảo luận một số khái niệm của RESTful API.

**Ràng buộc (Constraints)**

Để một API được coi là _RESTful_, nó phải tuân theo các ràng buộc kiến trúc sau:

- **Uniform Interface**: Phải có một cách thống nhất để tương tác với một server nhất định.
- **Client-Server**: Kiến trúc client-server được quản lý qua HTTP.
- **Stateless**: Không có ngữ cảnh client nào được lưu trên server giữa các yêu cầu.
- **Cacheable**: Mỗi phản hồi nên cho biết phản hồi đó có thể được cache hay không và trong bao lâu để client có thể cache phía client.
- **Layered system**: Kiến trúc ứng dụng cần được cấu thành từ nhiều layer.
- **Code on demand**: Trả về mã thực thi để hỗ trợ một phần của ứng dụng. _(tùy chọn)_

**HTTP Verbs**

HTTP định nghĩa một tập các phương thức request để chỉ ra hành động mong muốn trên một resource nhất định. Dù chúng cũng có thể là danh từ, các phương thức request này đôi khi được gọi là _HTTP verbs_. Mỗi phương thức triển khai một ngữ nghĩa khác nhau, nhưng một số đặc điểm chung được chia sẻ bởi một nhóm trong số chúng.

Dưới đây là một số HTTP verb thường dùng:

- **GET**: Yêu cầu một biểu diễn của resource được chỉ định.
- **HEAD**: Phản hồi giống với yêu cầu `GET`, nhưng không có phần thân phản hồi.
- **POST**: Gửi một entity đến resource được chỉ định, thường gây ra thay đổi trạng thái hoặc tác dụng phụ trên server.
- **PUT**: Thay thế toàn bộ biểu diễn hiện tại của resource đích bằng payload của yêu cầu.
- **DELETE**: Xóa resource được chỉ định.
- **PATCH**: Áp dụng các chỉnh sửa một phần cho một resource.

**Mã phản hồi HTTP (HTTP response codes)**

[Mã trạng thái phản hồi HTTP](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) cho biết một yêu cầu HTTP cụ thể đã được hoàn thành thành công hay chưa.

Tiêu chuẩn định nghĩa năm nhóm:

- 1xx - Phản hồi thông tin (Informational).
- 2xx - Phản hồi thành công (Successful).
- 3xx - Phản hồi chuyển hướng (Redirection).
- 4xx - Phản hồi lỗi client (Client error).
- 5xx - Phản hồi lỗi server (Server error).

Ví dụ, HTTP 200 nghĩa là yêu cầu đã thành công.

### Ưu điểm

Hãy thảo luận một số ưu điểm của REST API:

- Đơn giản và dễ hiểu.
- Linh hoạt và di động (portable).
- Hỗ trợ caching tốt.
- Client và server được tách rời.

### Nhược điểm

Hãy thảo luận một số nhược điểm của REST API:

- Over-fetching dữ liệu.
- Đôi khi cần nhiều vòng gọi (round trip) đến server.

### Trường hợp sử dụng

REST API được sử dụng gần như phổ biến và là tiêu chuẩn mặc định để thiết kế API. Nhìn chung, REST API khá linh hoạt và có thể phù hợp với hầu hết các tình huống.

### Ví dụ

Đây là một ví dụ sử dụng REST API thao tác trên resource **users**.

| URI           | HTTP verb | Mô tả                  |
| ------------- | --------- | ---------------------- |
| /users        | GET       | Lấy tất cả users       |
| /users/\{id\} | GET       | Lấy user theo id       |
| /users        | POST      | Thêm user mới          |
| /users/\{id\} | PATCH     | Cập nhật user theo id  |
| /users/\{id\} | DELETE    | Xóa user theo id       |

_Còn rất nhiều điều để học về REST API, tôi rất khuyến nghị tìm hiểu về [Hypermedia as the Engine of Application State (HATEOAS)](https://en.wikipedia.org/wiki/HATEOAS)._

## GraphQL

[GraphQL](https://graphql.org) là một ngôn ngữ truy vấn và runtime phía server cho API, ưu tiên trả về cho client chính xác dữ liệu họ yêu cầu và không hơn. Nó được [Facebook](https://engineering.fb.com) phát triển và sau đó được mã nguồn mở vào năm 2015.

GraphQL được thiết kế để làm cho API nhanh, linh hoạt và thân thiện với lập trình viên. Ngoài ra, GraphQL cho phép người duy trì API thêm hoặc đánh dấu deprecated các field mà không ảnh hưởng đến các query hiện có. Lập trình viên có thể xây dựng API theo bất kỳ phương pháp nào họ thích, và đặc tả GraphQL sẽ đảm bảo chúng hoạt động theo cách có thể dự đoán được đối với client.

_Trong GraphQL, đơn vị cơ bản là một query._

### Khái niệm

Hãy cùng thảo luận ngắn gọn một số khái niệm chính trong GraphQL:

**Schema**

GraphQL schema mô tả các chức năng mà client có thể sử dụng khi kết nối đến GraphQL server.

**Queries**

Query là một yêu cầu do client gửi. Nó có thể bao gồm các field và argument cho query. Loại thao tác của query cũng có thể là một [mutation](https://graphql.org/learn/queries/#mutations), cung cấp cách để thay đổi dữ liệu phía server.

**Resolvers**

Resolver là một tập các hàm tạo ra phản hồi cho một query GraphQL. Nói đơn giản, resolver đóng vai trò là bộ xử lý query GraphQL.

### Ưu điểm

Hãy thảo luận một số ưu điểm của GraphQL:
- Loại bỏ over-fetching dữ liệu.
- Schema được định nghĩa rõ ràng.
- Hỗ trợ code generation.
- Tối ưu hóa payload.

### Nhược điểm

Hãy thảo luận một số nhược điểm của GraphQL:

- Chuyển độ phức tạp sang phía server.
- Caching trở nên khó khăn.
- Versioning không rõ ràng.
- N+1 problem.

### Trường hợp sử dụng

GraphQL thực sự cần thiết trong các tình huống sau:

- Giảm băng thông sử dụng của ứng dụng vì có thể truy vấn nhiều resource trong một query.
- Tạo prototype nhanh cho các hệ thống phức tạp.
- Khi làm việc với một mô hình dữ liệu dạng đồ thị (graph-like).

### Ví dụ

Đây là một GraphQL schema định nghĩa một type `User` và một type `Query`.

```graphql
type Query {
  getUser: User
}

type User {
  id: ID
  name: String
  city: String
  state: String
}
```

Dựa trên schema trên, client có thể dễ dàng yêu cầu các field cần thiết mà không phải lấy toàn bộ resource hay đoán xem API có thể trả về gì.

```graphql
{
  getUser {
    id
    name
    city
  }
}
```

Điều này sẽ cho client phản hồi như sau:

```json
{
  "getUser": {
    "id": 123,
    "name": "Karan",
    "city": "San Francisco"
  }
}
```

_Tìm hiểu thêm về GraphQL tại [graphql.org](https://graphql.org)._

## gRPC

[gRPC](https://grpc.io) là một framework [Remote Procedure Call (RPC)](https://en.wikipedia.org/wiki/Remote_procedure_call) mã nguồn mở, hiện đại và hiệu năng cao, có thể chạy trong mọi môi trường. Nó có thể kết nối hiệu quả các service bên trong và giữa các data center, với hỗ trợ có thể cắm thêm cho load balancing, tracing, health checking, authentication và nhiều tính năng khác.

### Khái niệm

Hãy thảo luận một số khái niệm chính của gRPC.

**Protocol buffers**

Protocol buffers cung cấp một cơ chế tuần tự hóa dữ liệu có cấu trúc, mở rộng được, độc lập với ngôn ngữ và nền tảng, theo cách tương thích cả tiến lẫn lùi (forward và backward-compatible). Nó giống JSON, nhưng nhỏ gọn và nhanh hơn, đồng thời sinh ra các binding cho ngôn ngữ gốc.

**Service definition**

Giống nhiều hệ thống RPC, gRPC dựa trên ý tưởng định nghĩa một service và chỉ rõ các phương thức có thể gọi từ xa cùng tham số và kiểu trả về. gRPC sử dụng protocol buffers làm [Interface Definition Language (IDL)](https://en.wikipedia.org/wiki/Interface_description_language) để mô tả cả interface của service và cấu trúc các message payload.

### Ưu điểm

Hãy thảo luận một số ưu điểm của gRPC:

- Nhẹ và hiệu quả.
- Hiệu năng cao.
- Hỗ trợ code generation tích hợp sẵn.
- Streaming hai chiều.

### Nhược điểm

Hãy thảo luận một số nhược điểm của gRPC:

- Tương đối mới so với REST và GraphQL.
- Hỗ trợ trình duyệt còn hạn chế.
- Đường cong học tập dốc hơn.
- Không dễ đọc đối với con người.

### Trường hợp sử dụng

Dưới đây là một số trường hợp sử dụng tốt cho gRPC:

- Giao tiếp thời gian thực qua streaming hai chiều.
- Giao tiếp hiệu quả giữa các service trong microservices.
- Giao tiếp độ trễ thấp và thông lượng cao.
- Môi trường đa ngôn ngữ (polyglot).

### Ví dụ

Đây là một ví dụ cơ bản về một gRPC service được định nghĩa trong file `*.proto`. Dựa trên định nghĩa này, chúng ta có thể dễ dàng sinh code cho service `HelloService` bằng ngôn ngữ lập trình mà mình chọn.

```protobuf
service HelloService {
  rpc SayHello (HelloRequest) returns (HelloResponse);
}

message HelloRequest {
  string greeting = 1;
}

message HelloResponse {
  string reply = 1;
}
```

## REST vs GraphQL vs gRPC

Bây giờ chúng ta đã biết cách hoạt động của các kỹ thuật thiết kế API này, hãy so sánh chúng theo các tiêu chí sau:

- Có gây ra ghép nối chặt (tight coupling) không?
- Các API _nói nhiều_ (chatty) đến mức nào (số lần gọi API riêng biệt để lấy thông tin cần thiết)?
- Hiệu năng ra sao?
- Tích hợp phức tạp đến mức nào?
- Caching hoạt động tốt đến đâu?
- Công cụ tích hợp sẵn và code generation thế nào?
- Khả năng khám phá API (discoverability) ra sao?
- Việc versioning API dễ đến mức nào?

| Loại    | Coupling | Chattiness | Performance | Complexity | Caching | Codegen | Discoverability | Versioning |
| ------- | -------- | ---------- | ----------- | ---------- | ------- | ------- | --------------- | ---------- |
| REST    | Low      | High       | Good        | Medium     | Great   | Bad     | Good            | Easy       |
| GraphQL | Medium   | Low        | Good        | High       | Custom  | Good    | Good            | Custom     |
| gRPC    | High     | Medium     | Great       | Low        | Custom  | Great   | Bad             | Hard       |

### Công nghệ API nào tốt hơn?

Câu trả lời là không cái nào cả. Không có viên đạn bạc vì mỗi công nghệ đều có ưu và nhược điểm riêng. Người dùng chỉ quan tâm đến việc sử dụng API của chúng ta một cách nhất quán, vì vậy hãy tập trung vào domain và yêu cầu của bạn khi thiết kế API.

# Long polling, WebSockets, Server-Sent Events (SSE)

Các ứng dụng web ban đầu được phát triển xoay quanh mô hình client-server, trong đó web client luôn là bên khởi tạo giao dịch, như yêu cầu dữ liệu từ server. Vì vậy, không có cơ chế để server tự gửi, hay đẩy (push), dữ liệu đến client mà không cần client gửi yêu cầu trước. Hãy thảo luận một số cách tiếp cận để khắc phục vấn đề này.

## Long polling

HTTP Long polling là một kỹ thuật được dùng để đẩy thông tin đến client từ server càng sớm càng tốt. Nhờ vậy, server không phải chờ client gửi yêu cầu.

Trong long polling, server không đóng kết nối ngay khi nhận yêu cầu từ client. Thay vào đó, server chỉ phản hồi khi có thông điệp mới hoặc khi đạt đến ngưỡng timeout.

![long-polling](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/long-polling.png)

Khi client nhận được phản hồi, nó ngay lập tức gửi một yêu cầu mới đến server để tạo một kết nối đang chờ mới nhằm gửi dữ liệu đến client, và thao tác này được lặp lại. Với cách tiếp cận này, server mô phỏng tính năng server push thời gian thực.

### Cách hoạt động

Hãy cùng hiểu cách long polling hoạt động:

1. Client thực hiện một yêu cầu ban đầu và chờ phản hồi.
2. Server nhận yêu cầu và trì hoãn việc gửi bất cứ thứ gì cho đến khi có cập nhật.
3. Khi có cập nhật, phản hồi được gửi đến client.
4. Client nhận phản hồi và thực hiện yêu cầu mới ngay lập tức hoặc sau một khoảng thời gian xác định để thiết lập lại kết nối.

### Ưu điểm

Dưới đây là một số ưu điểm của long polling:

- Dễ triển khai, phù hợp với các dự án quy mô nhỏ.
- Gần như được hỗ trợ phổ biến.

### Nhược điểm

Nhược điểm lớn của long polling là nó thường không có khả năng mở rộng. Dưới đây là một số lý do khác:

- Mỗi lần đều tạo một kết nối mới, có thể gây tốn tài nguyên cho server.
- Việc đảm bảo thứ tự thông điệp đáng tin cậy có thể là vấn đề khi có nhiều yêu cầu.
- Độ trễ tăng lên vì server phải chờ một yêu cầu mới.

## WebSockets

WebSocket cung cấp các kênh giao tiếp full-duplex qua một kết nối TCP duy nhất. Đây là kết nối bền vững giữa client và server, mà cả hai bên đều có thể dùng để bắt đầu gửi dữ liệu bất cứ lúc nào.

Client thiết lập kết nối WebSocket thông qua một quá trình gọi là WebSocket handshake. Nếu quá trình thành công, server và client có thể trao đổi dữ liệu theo cả hai chiều vào bất kỳ thời điểm nào. Giao thức WebSocket cho phép giao tiếp giữa client và server với overhead thấp hơn, tạo điều kiện truyền dữ liệu thời gian thực từ và đến server.

![websockets](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/websockets.png)

Điều này được thực hiện nhờ cung cấp một cách chuẩn hóa để server gửi nội dung đến client mà không cần được yêu cầu, đồng thời cho phép các thông điệp được truyền qua lại trong khi kết nối vẫn mở.

### Cách hoạt động

Hãy cùng hiểu cách WebSocket hoạt động:

1. Client khởi tạo quá trình WebSocket handshake bằng cách gửi một yêu cầu.
2. Yêu cầu cũng chứa một header [HTTP Upgrade](https://en.wikipedia.org/wiki/HTTP/1.1_Upgrade_header) cho phép yêu cầu chuyển sang giao thức WebSocket (`ws://`).
3. Server gửi phản hồi cho client, xác nhận yêu cầu handshake WebSocket.
4. Kết nối WebSocket được mở khi client nhận được phản hồi handshake thành công.
5. Lúc này client và server có thể bắt đầu gửi dữ liệu theo cả hai chiều, cho phép giao tiếp thời gian thực.
6. Kết nối được đóng khi server hoặc client quyết định đóng.

### Ưu điểm

Dưới đây là một số ưu điểm của WebSockets:

- Nhắn tin bất đồng bộ full-duplex.
- Mô hình bảo mật dựa trên origin tốt hơn.
- Nhẹ cho cả client và server.

### Nhược điểm

Hãy thảo luận một số nhược điểm của WebSockets:

- Các kết nối bị ngắt không được tự động khôi phục.
- Các trình duyệt cũ không hỗ trợ WebSockets (đang trở nên ít quan trọng hơn).

## Server-Sent Events (SSE)

Server-Sent Events (SSE) là một cách thiết lập giao tiếp dài hạn giữa client và server, cho phép server chủ động đẩy dữ liệu đến client.

![server-sent-events](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/server-sent-events.png)

Nó là một chiều (unidirectional), nghĩa là sau khi client gửi yêu cầu, nó chỉ có thể nhận phản hồi mà không thể gửi yêu cầu mới qua cùng kết nối đó.

### Cách hoạt động

Hãy cùng hiểu cách server-sent events hoạt động:

1. Client gửi một yêu cầu đến server.
2. Kết nối giữa client và server được thiết lập và giữ mở.
3. Server gửi phản hồi hoặc event đến client khi có dữ liệu mới.

### Ưu điểm

- Đơn giản để triển khai và sử dụng cho cả client lẫn server.
- Được hầu hết các trình duyệt hỗ trợ.
- Không gặp rắc rối với firewall.

### Nhược điểm

- Tính một chiều có thể gây hạn chế.
- Có giới hạn về số lượng kết nối mở tối đa.
- Không hỗ trợ dữ liệu nhị phân (binary).

# Geohashing và Quadtrees

## Geohashing

Geohashing là một phương pháp [geocoding](https://en.wikipedia.org/wiki/Address_geocoding) dùng để mã hóa tọa độ địa lý như vĩ độ và kinh độ thành các chuỗi chữ-số ngắn. Nó được [Gustavo Niemeyer](https://twitter.com/gniemeyer) tạo ra vào năm 2008.

Ví dụ, San Francisco với tọa độ `37.7564, -122.4016` có thể được biểu diễn dưới dạng geohash là `9q8yy9mf`.

### Geohashing hoạt động như thế nào?

Geohash là một spatial index phân cấp sử dụng bảng mã Base-32, ký tự đầu tiên trong geohash xác định vị trí ban đầu là một trong 32 ô. Ô này cũng chứa 32 ô con. Điều này có nghĩa là để biểu diễn một điểm, thế giới được chia đệ quy thành các ô nhỏ hơn và nhỏ hơn sau mỗi bit bổ sung, cho đến khi đạt được độ chính xác mong muốn. Hệ số độ chính xác cũng quyết định kích thước của ô.

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

Geohashing đảm bảo rằng các điểm gần nhau về mặt không gian nếu geohash của chúng có chung tiền tố dài hơn, nghĩa là chuỗi càng nhiều ký tự thì vị trí càng chính xác. Ví dụ, geohash `9q8yy9mf` và `9q8yy9vx` gần nhau về mặt không gian vì chúng có chung tiền tố `9q8yy9`.

Geohashing cũng có thể cung cấp một mức độ ẩn danh, vì chúng ta không cần để lộ vị trí chính xác của người dùng: tùy độ dài của geohash, ta chỉ biết người đó đang ở đâu đó trong một khu vực.

Kích thước ô của các geohash có độ dài khác nhau như sau:

| Độ dài geohash | Chiều rộng ô | Chiều cao ô |
| -------------- | ------------ | ----------- |
| 1              | 5000 km      | 5000 km     |
| 2              | 1250 km      | 1250 km     |
| 3              | 156 km       | 156 km      |
| 4              | 39.1 km      | 19.5 km     |
| 5              | 4.89 km      | 4.89 km     |
| 6              | 1.22 km      | 0.61 km     |
| 7              | 153 m        | 153 m       |
| 8              | 38.2 m       | 19.1 m      |
| 9              | 4.77 m       | 4.77 m      |
| 10             | 1.19 m       | 0.596 m     |
| 11             | 149 mm       | 149 mm      |
| 12             | 37.2 mm      | 18.6 mm     |

### Trường hợp sử dụng

Dưới đây là một số trường hợp sử dụng phổ biến của Geohashing:

- Đây là cách đơn giản để biểu diễn và lưu trữ một vị trí trong database.
- Nó cũng có thể được chia sẻ trên mạng xã hội dưới dạng URL vì dễ chia sẻ và dễ nhớ hơn so với vĩ độ và kinh độ.
- Chúng ta có thể tìm các láng giềng gần nhất của một điểm một cách hiệu quả thông qua các phép so sánh chuỗi rất đơn giản và tìm kiếm index hiệu quả.

### Ví dụ

Geohashing được sử dụng rộng rãi và được hỗ trợ bởi nhiều database phổ biến.

- [MySQL](https://www.mysql.com)
- [Redis](https://redis.io)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Google Cloud Firestore](https://cloud.google.com/firestore)

## Quadtrees

Quadtree là một cấu trúc dữ liệu dạng cây trong đó mỗi node nội bộ có đúng bốn node con. Chúng thường được dùng để phân vùng không gian hai chiều bằng cách chia đệ quy nó thành bốn góc phần tư hoặc vùng. Mỗi node con hoặc node lá lưu thông tin không gian. Quadtree là phiên bản hai chiều của [Octree](https://en.wikipedia.org/wiki/Octree), dùng để phân vùng không gian ba chiều.

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

### Các loại Quadtree

Quadtree có thể được phân loại theo kiểu dữ liệu mà chúng biểu diễn, bao gồm vùng, điểm, đường và đường cong. Dưới đây là các loại quadtree phổ biến:

- Point quadtrees
- Point-region (PR) quadtrees
- Polygonal map (PM) quadtrees
- Compressed quadtrees
- Edge quadtrees

### Tại sao cần Quadtrees?

Vĩ độ và kinh độ chưa đủ sao? Tại sao lại cần quadtree? Dù về lý thuyết, dùng vĩ độ và kinh độ chúng ta có thể xác định các điểm gần nhau đến mức nào bằng [khoảng cách Euclid](https://en.wikipedia.org/wiki/Euclidean_distance), nhưng với các trường hợp sử dụng thực tế, cách này không thể mở rộng vì tính chất tốn CPU khi tập dữ liệu lớn.

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

Quadtree cho phép chúng ta tìm các điểm trong một phạm vi hai chiều một cách hiệu quả, trong đó các điểm được định nghĩa là tọa độ vĩ độ/kinh độ hoặc tọa độ Descartes (x, y). Ngoài ra, chúng ta có thể tiết kiệm thêm tính toán bằng cách chỉ chia nhỏ một node sau khi đạt đến một ngưỡng nhất định. Và khi áp dụng các thuật toán ánh xạ như [đường cong Hilbert](https://en.wikipedia.org/wiki/Hilbert_curve), chúng ta dễ dàng cải thiện hiệu năng range query.

### Trường hợp sử dụng

Dưới đây là một số cách dùng phổ biến của quadtree:

- Biểu diễn, xử lý và nén ảnh.
- Spatial indexing và range query.
- Các dịch vụ dựa trên vị trí như Google Maps, Uber, v.v.
- Tạo lưới (mesh generation) và đồ họa máy tính.
- Lưu trữ dữ liệu thưa (sparse data).

# Circuit breaker

Circuit breaker là một design pattern dùng để phát hiện lỗi và đóng gói logic ngăn một lỗi liên tục tái diễn trong thời gian bảo trì, khi hệ thống bên ngoài gặp sự cố tạm thời, hoặc khi hệ thống gặp khó khăn bất ngờ.

![circuit-breaker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/circuit-breaker/circuit-breaker.png)

Ý tưởng cơ bản của circuit breaker rất đơn giản. Chúng ta bọc một lời gọi hàm cần được bảo vệ trong một object circuit breaker, object này giám sát các lỗi. Khi số lỗi đạt đến một ngưỡng nhất định, circuit breaker sẽ "ngắt" (trip), và mọi lời gọi tiếp theo đến circuit breaker sẽ trả về lỗi ngay lập tức mà không hề thực hiện lời gọi được bảo vệ. Thông thường, chúng ta cũng muốn có một cảnh báo giám sát nào đó khi circuit breaker bị ngắt.

## Tại sao cần circuit breaking?

Các phần mềm thường gọi từ xa đến phần mềm chạy ở tiến trình khác, có thể trên các máy khác nhau qua mạng. Một trong những khác biệt lớn giữa lời gọi trong bộ nhớ và lời gọi từ xa là lời gọi từ xa có thể thất bại, hoặc bị treo mà không có phản hồi cho đến khi hết thời gian chờ. Tệ hơn nữa, nếu có nhiều caller cùng gọi một supplier không phản hồi, chúng ta có thể cạn kiệt tài nguyên quan trọng, dẫn đến lỗi lan truyền (cascading failure) qua nhiều hệ thống.

## Các trạng thái

Hãy thảo luận các trạng thái của circuit breaker:

### Closed

Khi mọi thứ bình thường, circuit breaker vẫn ở trạng thái đóng và mọi yêu cầu đều đi qua đến các service như bình thường. Nếu số lỗi tăng vượt quá ngưỡng, circuit breaker sẽ ngắt và chuyển sang trạng thái mở (open).

### Open

Ở trạng thái này, circuit breaker trả về lỗi ngay lập tức mà không hề gọi đến các service. Circuit breaker chuyển sang trạng thái half-open sau khi một khoảng timeout nhất định trôi qua. Thông thường, sẽ có một hệ thống giám sát nơi khoảng timeout này được chỉ định.

### Half-open

Ở trạng thái này, circuit breaker cho phép một số lượng yêu cầu hạn chế từ service đi qua và thực thi thao tác. Nếu các yêu cầu thành công, circuit breaker sẽ chuyển sang trạng thái closed. Tuy nhiên, nếu các yêu cầu tiếp tục thất bại, nó sẽ quay lại trạng thái open.

# Rate Limiting

Rate limiting là việc ngăn tần suất của một thao tác vượt quá giới hạn đã định. Trong các hệ thống quy mô lớn, rate limiting thường được dùng để bảo vệ các service và tài nguyên nền. Rate limiting thường được dùng như một cơ chế phòng thủ trong hệ thống phân tán, để các tài nguyên dùng chung có thể duy trì tính khả dụng. Nó cũng bảo vệ API khỏi việc sử dụng quá mức ngoài ý muốn hoặc độc hại, bằng cách giới hạn số lượng yêu cầu có thể đến API trong một khoảng thời gian nhất định.

![rate-limiting](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/rate-limiting/rate-limiting.png)

## Tại sao cần Rate Limiting?

Rate limiting là một phần rất quan trọng của bất kỳ hệ thống quy mô lớn nào và có thể được dùng để đạt được các mục đích sau:

- Tránh việc cạn kiệt tài nguyên do các cuộc tấn công Denial of Service (DoS).
- Rate limiting giúp kiểm soát chi phí vận hành bằng cách đặt giới hạn ảo cho việc auto-scaling tài nguyên, nếu không được giám sát có thể dẫn đến hóa đơn tăng theo cấp số nhân.
- Rate limiting có thể được dùng để phòng vệ hoặc giảm thiểu một số cuộc tấn công phổ biến.
- Đối với các API xử lý khối lượng dữ liệu khổng lồ, rate limiting có thể được dùng để kiểm soát luồng dữ liệu đó.

## Các thuật toán

Có nhiều thuật toán rate limiting cho API, mỗi thuật toán có ưu và nhược điểm riêng. Hãy cùng thảo luận ngắn gọn một số thuật toán này:

### Leaky Bucket

Leaky Bucket là một thuật toán cung cấp cách tiếp cận đơn giản, trực quan cho rate limiting thông qua một queue. Khi nhận một yêu cầu, hệ thống thêm nó vào cuối queue. Việc xử lý phần tử đầu tiên trong queue diễn ra theo một khoảng thời gian đều đặn hoặc theo nguyên tắc first-in, first-out (FIFO). Nếu queue đầy, các yêu cầu thêm vào sẽ bị loại bỏ (hay bị "rò rỉ" - leaked).

### Token Bucket

Ở đây chúng ta dùng khái niệm _bucket_. Khi một yêu cầu đến, một token từ bucket phải được lấy ra và xử lý. Yêu cầu sẽ bị từ chối nếu không có token nào trong bucket, và người gửi phải thử lại sau. Do đó, token bucket được làm đầy lại sau một khoảng thời gian nhất định.

### Fixed Window

Hệ thống dùng một cửa sổ có kích thước `n` giây để theo dõi tốc độ theo thuật toán fixed window. Mỗi yêu cầu đến sẽ tăng bộ đếm của cửa sổ. Hệ thống loại bỏ yêu cầu nếu bộ đếm vượt quá ngưỡng.

### Sliding Log

Rate limiting kiểu Sliding Log bao gồm việc theo dõi một log có dấu thời gian cho mỗi yêu cầu. Hệ thống lưu các log này trong một hash set hoặc bảng được sắp xếp theo thời gian. Nó cũng loại bỏ các log có dấu thời gian vượt quá ngưỡng. Khi có yêu cầu mới, chúng ta tính tổng các log để xác định tốc độ yêu cầu. Nếu yêu cầu sẽ vượt quá tốc độ ngưỡng, nó sẽ bị giữ lại.

### Sliding Window

Sliding Window là một cách tiếp cận lai, kết hợp chi phí xử lý thấp của thuật toán fixed window và điều kiện biên được cải thiện của sliding log. Giống thuật toán fixed window, chúng ta theo dõi một bộ đếm cho mỗi cửa sổ cố định. Tiếp theo, chúng ta tính giá trị có trọng số của tốc độ yêu cầu của cửa sổ trước dựa trên dấu thời gian hiện tại, để làm mượt các đợt bùng phát lưu lượng.

## Rate Limiting trong Hệ thống phân tán

Rate limiting trở nên phức tạp khi có liên quan đến hệ thống phân tán. Hai vấn đề chính đi kèm với rate limiting trong hệ thống phân tán là:

### Không nhất quán (Inconsistencies)

Khi dùng một cluster gồm nhiều node, chúng ta có thể cần áp dụng một chính sách rate limit toàn cục. Vì nếu mỗi node tự theo dõi rate limit của mình, một consumer có thể vượt quá giới hạn toàn cục khi gửi yêu cầu đến các node khác nhau. Số lượng node càng nhiều, người dùng càng có khả năng vượt quá giới hạn toàn cục.

Cách đơn giản nhất để giải quyết vấn đề này là dùng sticky session trên load balancer để mỗi consumer chỉ được gửi đến đúng một node, nhưng điều này gây ra thiếu khả năng chịu lỗi và các vấn đề về mở rộng. Một cách khác có thể là dùng một data store tập trung như [Redis](https://redis.io), nhưng điều này sẽ làm tăng độ trễ và gây ra race condition.

### Race Conditions

Vấn đề này xảy ra khi chúng ta dùng cách tiếp cận "get-then-set" ngây thơ, trong đó ta lấy bộ đếm rate limit hiện tại, tăng nó lên, rồi ghi lại vào data store. Vấn đề của mô hình này là trong thời gian thực hiện đầy đủ chu trình read-increment-store, các yêu cầu khác có thể lọt qua, và mỗi yêu cầu đều cố ghi bộ đếm với giá trị không hợp lệ (thấp hơn). Điều này cho phép một consumer gửi một số lượng rất lớn yêu cầu để vượt qua các kiểm soát rate limiting.

Một cách để tránh vấn đề này là dùng một cơ chế distributed locking quanh key, ngăn các tiến trình khác truy cập hoặc ghi vào bộ đếm. Tuy nhiên, lock sẽ trở thành một điểm nghẽn đáng kể và không mở rộng tốt. Một cách tiếp cận tốt hơn có thể là dùng cách "set-then-get", cho phép chúng ta nhanh chóng tăng và kiểm tra giá trị bộ đếm mà không để các thao tác atomic cản trở.

# Idempotency

Một thao tác là idempotent nếu việc thực hiện nó nhiều lần có kết quả giống như thực hiện một lần. Việc đặt email của người dùng thành `a@example.com` là idempotent, trong khi _"cộng $10 vào số dư"_ thì không, vì mỗi lần lặp lại đều làm thay đổi kết quả.

Trong hệ thống phân tán, mạng có thể làm mất phản hồi, client có thể bị timeout, và load balancer có thể retry. Kết quả là cùng một yêu cầu thường đến server nhiều hơn một lần. Idempotency chính là thứ giúp việc retry trở nên an toàn.

## Tại sao cần Idempotency?

Hãy xét một client gửi yêu cầu thanh toán và kết nối bị timeout. Client không thể biết liệu server chưa từng nhận yêu cầu, đã xử lý nhưng phản hồi bị mất, hay vẫn đang xử lý. Cách phục hồi an toàn duy nhất là retry, nhưng nếu không có idempotency, việc retry có thể khiến khách hàng bị trừ tiền hai lần.

Idempotency quan trọng vì:

- Nó làm cho việc retry trở nên an toàn, và đó là điều cho phép chúng ta xây dựng hệ thống đáng tin cậy trên nền mạng không đáng tin cậy.
- Hầu hết message broker cung cấp việc gửi _at-least-once_, nên consumer cuối cùng sẽ gặp thông điệp trùng lặp.
- Nó bảo vệ khỏi việc gửi trùng do người dùng nhấn đúp hoặc tải lại trang.
- Nó đơn giản hóa logic client, vì client có thể retry tích cực mà không cần suy luận về trạng thái của server.

## Idempotency trong HTTP

Một số phương thức HTTP là idempotent theo định nghĩa:

| Phương thức | Idempotent | Ghi chú                                                  |
| ----------- | ---------- | -------------------------------------------------------- |
| `GET`       | Có         | Đọc dữ liệu và không nên thay đổi trạng thái.            |
| `PUT`       | Có         | Thay thế resource bằng cùng một biểu diễn.               |
| `DELETE`    | Có         | Xóa một resource đã bị xóa là không có tác dụng (no-op). |
| `POST`      | Không      | Thường tạo một resource mới mỗi lần gọi.                 |
| `PATCH`     | Không      | Phụ thuộc vào ngữ nghĩa patch, ví dụ phép tăng dần.      |

Lưu ý rằng idempotent nghĩa là trạng thái của server giống nhau sau một hoặc nhiều lần gọi, chứ không có nghĩa là phản hồi giống hệt nhau. Ví dụ, một lần `DELETE` lặp lại có thể trả về `404` thay vì `200`.

## Idempotency keys

Với các thao tác không tự nhiên là idempotent, chẳng hạn như `POST /payments`, chúng ta có thể dùng một _idempotency key_. Client tạo một giá trị duy nhất (thường là UUID) và gửi nó cùng yêu cầu, ví dụ trong header `Idempotency-Key`. Server dùng nó để phát hiện trùng lặp.

Luồng xử lý như sau:

1. Client tạo một key duy nhất và gửi nó cùng với yêu cầu.
2. Server tìm key trong data store.
3. Nếu không tìm thấy key, server lưu key, xử lý yêu cầu và lưu phản hồi gắn với key đó.
4. Nếu tìm thấy key, server bỏ qua việc xử lý và trả về phản hồi đã lưu.

Một số chi tiết quan trọng cần cân nhắc:

- **Atomicity**: Việc kiểm tra key và ghi nhận key phải là atomic, nếu không hai lần retry đồng thời có thể cùng vượt qua bước kiểm tra. Có thể dùng unique constraint trong database hoặc `SET NX` trong [Redis](https://redis.io) cho việc này.
- **Request fingerprint**: Chúng ta cũng nên lưu hash của payload yêu cầu. Nếu cùng một key đến với payload khác, server nên từ chối thay vì trả về một phản hồi đã lưu không liên quan.
- **In-flight requests**: Một lần retry có thể đến khi yêu cầu gốc vẫn đang được xử lý. Server có thể trả về `409 Conflict` hoặc để lần retry chờ.
- **Expiry**: Key không cần tồn tại mãi mãi. Thời gian lưu giữ từ vài giờ đến vài ngày là phổ biến, và điều này giúp giới hạn chi phí lưu trữ.

## Idempotent consumers

Cùng ý tưởng này cũng áp dụng cho hệ thống bất đồng bộ. Vì message broker thường đảm bảo việc gửi _at-least-once_, consumer phải xử lý trùng lặp. Các cách tiếp cận phổ biến gồm:

- **Deduplication table**: Lưu ID của mỗi thông điệp đã xử lý và bỏ qua thông điệp nếu ID đã có. ID nên được ghi trong cùng một transaction với side effect.
- **Natural idempotency**: Thiết kế thao tác sao cho việc lặp lại không gây hại, ví dụ _"đặt trạng thái thành shipped"_ thay vì _"chuyển trạng thái tiếp"_.
- **Versioning**: Gắn version hoặc số thứ tự vào các cập nhật và bỏ qua mọi cập nhật không mới hơn trạng thái hiện tại.

## Đánh đổi

Idempotency không miễn phí. Chúng ta cần thêm bộ nhớ và lượt tra cứu cho các key, cùng logic bổ sung để xử lý yêu cầu đồng thời và yêu cầu đang xử lý. Cũng nên nhớ rằng xử lý _exactly-once_ nói chung không thể đạt được qua mạng, nhưng việc gửi _at-least-once_ kết hợp với xử lý idempotent cho cùng kết quả quan sát được, và được gọi là xử lý _effectively-once_.

# Service Discovery

Service discovery là việc phát hiện các service trong một mạng máy tính. Service Discovery Protocol (SDP) là một chuẩn mạng thực hiện việc phát hiện mạng bằng cách nhận diện các tài nguyên.

## Tại sao cần Service Discovery?

Trong một ứng dụng monolithic, các service gọi nhau thông qua các phương thức cấp ngôn ngữ hoặc lời gọi thủ tục. Tuy nhiên, các ứng dụng microservices hiện đại thường chạy trong môi trường ảo hóa hoặc container, nơi số lượng instance của một service và vị trí của chúng thay đổi động. Do đó, chúng ta cần một cơ chế cho phép client của service gửi yêu cầu đến một tập các instance service tạm thời và thay đổi liên tục.

## Triển khai

Có hai mẫu service discovery chính:

### Client-side discovery

![client-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/client-side-service-discovery.png)

Trong cách tiếp cận này, client lấy vị trí của một service khác bằng cách truy vấn một service registry, nơi chịu trách nhiệm quản lý và lưu trữ vị trí mạng của tất cả các service.

### Server-side discovery

![server-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/server-side-service-discovery.png)

Trong cách tiếp cận này, chúng ta dùng một thành phần trung gian như load balancer. Client gửi yêu cầu đến service thông qua load balancer, và load balancer sẽ chuyển tiếp yêu cầu đến một instance service đang khả dụng.

## Service Registry

Service registry về cơ bản là một database chứa vị trí mạng của các instance service mà client có thể liên hệ. Service Registry phải có tính sẵn sàng cao và luôn được cập nhật.

## Service Registration

Chúng ta cũng cần một cách để lấy thông tin service, thường được gọi là service registration. Hãy xem hai cách tiếp cận đăng ký service khả thi:

### Self-Registration

Khi dùng mô hình self-registration, một instance service chịu trách nhiệm tự đăng ký và hủy đăng ký mình trong Service Registry. Ngoài ra, nếu cần, instance service sẽ gửi các yêu cầu heartbeat để giữ cho đăng ký của mình còn hiệu lực.

### Third-party Registration

Registry theo dõi các thay đổi của các instance đang chạy bằng cách thăm dò (poll) môi trường triển khai hoặc đăng ký nhận sự kiện. Khi phát hiện một instance service mới khả dụng, nó ghi nhận instance đó vào database. Service Registry cũng hủy đăng ký các instance service đã bị dừng.

## Service mesh

Giao tiếp giữa các service là thiết yếu trong một ứng dụng phân tán, nhưng việc định tuyến giao tiếp này, cả bên trong lẫn giữa các cluster ứng dụng, trở nên ngày càng phức tạp khi số lượng service tăng lên. Service mesh cho phép giao tiếp giữa các service riêng lẻ được quản lý, có thể quan sát và an toàn. Nó hoạt động cùng một giao thức service discovery để phát hiện service. [Istio](https://istio.io/latest/about/service-mesh) và [envoy](https://www.envoyproxy.io) là một số công nghệ service mesh được sử dụng phổ biến nhất.

## Ví dụ

Dưới đây là một số công cụ hạ tầng service discovery thường được sử dụng:

- [etcd](https://etcd.io)
- [Consul](https://www.consul.io)
- [Apache Thrift](https://thrift.apache.org)
- [Apache Zookeeper](https://zookeeper.apache.org)

# SLA, SLO, SLI

Hãy cùng thảo luận ngắn gọn về SLA, SLO và SLI. Các khái niệm này chủ yếu liên quan đến khía cạnh kinh doanh và site reliability, nhưng vẫn nên biết.

## Tại sao chúng quan trọng?

SLA, SLO và SLI cho phép công ty định nghĩa, theo dõi và giám sát những cam kết dành cho người dùng về một service. Cùng nhau, SLA, SLO và SLI giúp các team tạo thêm niềm tin của người dùng vào service của họ, đồng thời nhấn mạnh việc cải tiến liên tục các quy trình xử lý và phản ứng sự cố.

## SLA

SLA, hay Service Level Agreement, là một thỏa thuận giữa công ty và người dùng của một service nhất định. SLA định nghĩa các cam kết khác nhau mà công ty đưa ra cho người dùng liên quan đến các chỉ số cụ thể, chẳng hạn như availability của service.

_SLA thường do bộ phận kinh doanh hoặc pháp lý của công ty soạn thảo._

## SLO

SLO, hay Service Level Objective, là cam kết mà công ty đưa ra cho người dùng về một chỉ số cụ thể, chẳng hạn như thời gian phản hồi sự cố hoặc uptime. SLO tồn tại bên trong SLA như các cam kết riêng lẻ nằm trong toàn bộ thỏa thuận với người dùng. SLO là mục tiêu cụ thể mà service phải đạt để tuân thủ SLA. SLO luôn nên đơn giản, được định nghĩa rõ ràng và dễ đo lường để xác định liệu mục tiêu có đang được đáp ứng hay không.

## SLI

SLI, hay Service Level Indicator, là một chỉ số quan trọng dùng để xác định liệu SLO có đang được đáp ứng hay không. Đây là giá trị đo được của chỉ số được mô tả trong SLO. Để duy trì sự tuân thủ SLA, giá trị của SLI luôn phải đạt hoặc vượt giá trị do SLO quy định.

# Disaster recovery

Disaster recovery (DR) là quá trình khôi phục quyền truy cập và chức năng của hạ tầng sau các sự kiện như thiên tai, tấn công mạng, hoặc thậm chí gián đoạn kinh doanh.

Disaster recovery dựa vào việc nhân bản dữ liệu và xử lý máy tính sang một địa điểm ngoài cơ sở, không bị ảnh hưởng bởi thảm họa. Khi server ngừng hoạt động do thảm họa, doanh nghiệp cần khôi phục dữ liệu bị mất từ địa điểm thứ hai nơi dữ liệu được sao lưu. Lý tưởng nhất, tổ chức có thể chuyển xử lý máy tính sang địa điểm từ xa đó để tiếp tục vận hành.

_Disaster Recovery thường không được thảo luận tích cực trong các buổi phỏng vấn system design, nhưng điều quan trọng là có một số hiểu biết cơ bản về chủ đề này. Bạn có thể tìm hiểu thêm về disaster recovery trong [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html)._

## Tại sao disaster recovery lại quan trọng?

Disaster recovery có thể mang lại các lợi ích sau:

- Giảm thiểu gián đoạn và downtime
- Hạn chế thiệt hại
- Khôi phục nhanh chóng
- Giữ chân khách hàng tốt hơn

## Thuật ngữ

Hãy thảo luận một số thuật ngữ quan trọng liên quan đến disaster recovery:

![disaster-recovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/disaster-recovery/disaster-recovery.png)

### RTO

Recovery Time Objective (RTO) là khoảng trì hoãn tối đa có thể chấp nhận giữa thời điểm gián đoạn service và thời điểm khôi phục service. Nó xác định khoảng thời gian nào được coi là chấp nhận được khi service không khả dụng.

### RPO

Recovery Point Objective (RPO) là khoảng thời gian tối đa có thể chấp nhận kể từ điểm khôi phục dữ liệu gần nhất. Nó xác định mức mất dữ liệu nào được coi là chấp nhận được giữa điểm khôi phục gần nhất và thời điểm gián đoạn service.

## Các chiến lược

Nhiều chiến lược disaster recovery (DR) khác nhau có thể là một phần của kế hoạch disaster recovery.

### Back-up

Đây là hình thức disaster recovery đơn giản nhất, bao gồm việc lưu trữ dữ liệu ở ngoài cơ sở hoặc trên một ổ đĩa di động.

### Cold Site

Với kiểu disaster recovery này, tổ chức thiết lập hạ tầng cơ bản tại một địa điểm thứ hai.

### Hot site

Hot site luôn duy trì các bản sao dữ liệu được cập nhật. Hot site mất nhiều thời gian để thiết lập và tốn kém hơn cold site, nhưng chúng giảm đáng kể thời gian downtime.

# Virtual Machines (VMs) và Containers

Trước khi thảo luận về virtualization và containerization, hãy tìm hiểu virtual machine (VM) và container là gì.

## Virtual Machines (VM)

Virtual Machine (VM) là một môi trường ảo hoạt động như một hệ thống máy tính ảo, có CPU, bộ nhớ, giao diện mạng và lưu trữ riêng, được tạo trên một hệ thống phần cứng vật lý. Một phần mềm gọi là hypervisor tách tài nguyên của máy khỏi phần cứng và cấp phát phù hợp để VM có thể sử dụng.

VM được cô lập khỏi phần còn lại của hệ thống, và nhiều VM có thể tồn tại trên cùng một phần cứng, như một server. Chúng có thể được di chuyển giữa các host server tùy theo nhu cầu hoặc để sử dụng tài nguyên hiệu quả hơn.

### Hypervisor là gì?

Hypervisor đôi khi được gọi là Virtual Machine Monitor (VMM), cô lập hệ điều hành và tài nguyên khỏi các máy ảo, đồng thời cho phép tạo và quản lý các VM đó. Hypervisor coi các tài nguyên như CPU, bộ nhớ và lưu trữ là một pool tài nguyên có thể dễ dàng cấp phát lại giữa các guest hiện có hoặc các máy ảo mới.

### Tại sao dùng Virtual Machine?

Hợp nhất server (server consolidation) là lý do hàng đầu để dùng VM. Hầu hết các triển khai hệ điều hành và ứng dụng chỉ sử dụng một lượng nhỏ tài nguyên vật lý sẵn có. Bằng cách ảo hóa server, chúng ta có thể đặt nhiều server ảo lên mỗi server vật lý để cải thiện việc sử dụng phần cứng. Điều này giúp chúng ta không cần mua thêm tài nguyên vật lý.

VM cung cấp một môi trường được cô lập khỏi phần còn lại của hệ thống, nên bất cứ thứ gì chạy trong VM sẽ không can thiệp vào những thứ khác chạy trên phần cứng host. Vì VM được cô lập, chúng là lựa chọn tốt để kiểm thử ứng dụng mới hoặc thiết lập môi trường production. Chúng ta cũng có thể chạy một VM chuyên dụng để hỗ trợ một trường hợp sử dụng cụ thể.

## Containers

Container là một đơn vị phần mềm tiêu chuẩn, đóng gói code và tất cả các phụ thuộc của nó, chẳng hạn như các phiên bản runtime và thư viện cụ thể, để ứng dụng chạy nhanh chóng và đáng tin cậy từ môi trường tính toán này sang môi trường khác. Container cung cấp một cơ chế đóng gói logic, trong đó ứng dụng được trừu tượng hóa khỏi môi trường mà nó thực sự chạy. Sự tách rời này cho phép các ứng dụng dựa trên container được triển khai dễ dàng và nhất quán, bất kể môi trường đích là gì.

### Tại sao cần container?

Hãy thảo luận một số ưu điểm của việc dùng container:

**Phân tách trách nhiệm (Separation of responsibility)**

Containerization mang lại sự phân tách trách nhiệm rõ ràng: lập trình viên tập trung vào logic ứng dụng và các phụ thuộc, trong khi đội vận hành có thể tập trung vào triển khai và quản lý.

**Tính di động của khối lượng công việc (Workload portability)**

Container có thể chạy hầu như ở bất cứ đâu, giúp việc phát triển và triển khai dễ dàng hơn rất nhiều.

**Cô lập ứng dụng (Application isolation)**

Container ảo hóa tài nguyên CPU, bộ nhớ, lưu trữ và mạng ở cấp hệ điều hành, cung cấp cho lập trình viên một góc nhìn về OS được cô lập một cách logic khỏi các ứng dụng khác.

**Phát triển linh hoạt (Agile development)**

Container cho phép lập trình viên di chuyển nhanh hơn nhiều bằng cách tránh các lo ngại về phụ thuộc và môi trường.

**Vận hành hiệu quả (Efficient operations)**

Container nhẹ và cho phép chúng ta chỉ sử dụng đúng lượng tài nguyên tính toán cần thiết.

## Virtualization và Containerization

![virtualization-vs-containerization](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/virtual-machines-and-containers/virtualization-vs-containerization.png)

Trong virtualization truyền thống, một hypervisor ảo hóa phần cứng vật lý. Kết quả là mỗi máy ảo chứa một guest OS, một bản sao ảo của phần cứng mà OS cần để chạy, cùng ứng dụng và các thư viện, phụ thuộc đi kèm.

Thay vì ảo hóa phần cứng bên dưới, container ảo hóa hệ điều hành, nên mỗi container chỉ chứa ứng dụng và các phụ thuộc của nó, khiến chúng nhẹ hơn nhiều so với VM. Container cũng chia sẻ kernel của OS và chỉ dùng một phần nhỏ bộ nhớ mà VM cần.

# OAuth 2.0 và OpenID Connect (OIDC)

## OAuth 2.0

OAuth 2.0, viết tắt của Open Authorization, là một chuẩn được thiết kế để cấp quyền truy cập có sự đồng ý đến các tài nguyên thay mặt người dùng, mà không bao giờ phải chia sẻ thông tin đăng nhập của người dùng. OAuth 2.0 là một giao thức ủy quyền (authorization) chứ không phải giao thức xác thực (authentication); nó được thiết kế chủ yếu như một phương tiện cấp quyền truy cập đến một tập các tài nguyên, ví dụ API từ xa hoặc dữ liệu của người dùng.

### Khái niệm

Giao thức OAuth 2.0 định nghĩa các thực thể sau:

- **Resource Owner**: Người dùng hoặc hệ thống sở hữu các tài nguyên được bảo vệ và có thể cấp quyền truy cập đến chúng.
- **Client**: Client là hệ thống cần truy cập các tài nguyên được bảo vệ.
- **Authorization Server**: Server này nhận yêu cầu từ Client để lấy Access Token và cấp chúng sau khi xác thực thành công và Resource Owner đồng ý.
- **Resource Server**: Server bảo vệ tài nguyên của người dùng và nhận yêu cầu truy cập từ Client. Nó chấp nhận và xác thực Access Token từ Client rồi trả về tài nguyên phù hợp.
- **Scopes**: Được dùng để chỉ rõ chính xác mục đích mà quyền truy cập tài nguyên có thể được cấp. Các giá trị scope hợp lệ, và chúng liên quan đến tài nguyên nào, phụ thuộc vào Resource Server.
- **Access Token**: Một đoạn dữ liệu đại diện cho quyền truy cập tài nguyên thay mặt người dùng cuối.

### OAuth 2.0 hoạt động như thế nào?

Hãy cùng tìm hiểu cách OAuth 2.0 hoạt động:

![oauth2](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/oauth2-and-openid-connect/oauth2.png)

1. Client yêu cầu ủy quyền từ Authorization Server, cung cấp client id và secret để định danh. Nó cũng cung cấp các scope và một endpoint URI để gửi Access Token hoặc Authorization Code.
2. Authorization Server xác thực client và kiểm tra xem các scope được yêu cầu có được phép hay không.
3. Resource owner tương tác với authorization server để cấp quyền truy cập.
4. Authorization Server chuyển hướng trở lại client với Authorization Code hoặc Access Token, tùy thuộc vào grant type. Refresh Token cũng có thể được trả về.
5. Với Access Token, client có thể yêu cầu truy cập tài nguyên từ Resource Server.

### Nhược điểm

Dưới đây là những nhược điểm phổ biến nhất của OAuth 2.0:

- Thiếu các tính năng bảo mật tích hợp sẵn.
- Không có triển khai chuẩn.
- Không có tập scope chung.

## OpenID Connect

OAuth 2.0 chỉ được thiết kế cho _authorization_, tức là cấp quyền truy cập dữ liệu và tính năng từ ứng dụng này sang ứng dụng khác. OpenID Connect (OIDC) là một lớp mỏng nằm trên OAuth 2.0, bổ sung thông tin đăng nhập và hồ sơ của người đang đăng nhập.

Khi một Authorization Server hỗ trợ OIDC, nó đôi khi được gọi là Identity Provider (IdP), vì nó cung cấp thông tin về Resource Owner trở lại Client. OpenID Connect tương đối mới nên mức độ áp dụng và việc triển khai các thực hành tốt nhất trong ngành còn thấp hơn so với OAuth.

### Khái niệm

Giao thức OpenID Connect (OIDC) định nghĩa các thực thể sau:

- **Relying Party**: Ứng dụng hiện tại.
- **OpenID Provider**: Về cơ bản là một service trung gian, cung cấp một mã dùng một lần (one-time code) cho Relying Party.
- **Token Endpoint**: Một web server chấp nhận One-Time Code (OTC) và cung cấp một access code có hiệu lực trong một giờ. Điểm khác biệt chính giữa OIDC và OAuth 2.0 là token được cung cấp dưới dạng JSON Web Token (JWT).
- **UserInfo Endpoint**: Relying Party giao tiếp với endpoint này, cung cấp một token an toàn và nhận thông tin về người dùng cuối.

Cả OAuth 2.0 và OIDC đều dễ triển khai và dựa trên JSON, được hầu hết các ứng dụng web và di động hỗ trợ. Tuy nhiên, đặc tả OpenID Connect (OIDC) chặt chẽ hơn so với OAuth cơ bản.

# Single Sign-On (SSO)

Single Sign-On (SSO) là một quy trình xác thực trong đó người dùng được cấp quyền truy cập vào nhiều ứng dụng hoặc website chỉ bằng một bộ thông tin đăng nhập duy nhất. Điều này giúp người dùng không phải đăng nhập riêng vào từng ứng dụng khác nhau.

Thông tin đăng nhập của người dùng và các thông tin nhận dạng khác được lưu trữ và quản lý bởi một hệ thống tập trung gọi là Identity Provider (IdP). Identity Provider là một hệ thống đáng tin cậy, cung cấp quyền truy cập đến các website và ứng dụng khác.

Các hệ thống xác thực Single Sign-On (SSO) thường được dùng trong môi trường doanh nghiệp, nơi nhân viên cần truy cập nhiều ứng dụng của tổ chức.

## Các thành phần

Hãy thảo luận một số thành phần chính của Single Sign-On (SSO).

### Identity Provider (IdP)

Thông tin định danh người dùng được lưu trữ và quản lý bởi một hệ thống tập trung gọi là Identity Provider (IdP). Identity Provider xác thực người dùng và cấp quyền truy cập cho service provider.

Identity provider có thể trực tiếp xác thực người dùng bằng cách kiểm tra tên người dùng và mật khẩu, hoặc bằng cách kiểm tra một khẳng định (assertion) về danh tính người dùng do một identity provider khác đưa ra. Identity provider đảm nhận việc quản lý định danh người dùng, giúp service provider không phải gánh trách nhiệm này.

### Service Provider

Service provider cung cấp dịch vụ cho người dùng cuối. Họ dựa vào identity provider để xác nhận danh tính người dùng, và thông thường một số thuộc tính nhất định về người dùng được identity provider quản lý. Service provider cũng có thể duy trì một tài khoản cục bộ cho người dùng cùng các thuộc tính riêng biệt của dịch vụ của họ.

### Identity Broker

Identity broker đóng vai trò trung gian, kết nối nhiều service provider với các identity provider khác nhau. Sử dụng Identity Broker, chúng ta có thể thực hiện single sign-on trên bất kỳ ứng dụng nào mà không cần lo lắng về giao thức mà nó tuân theo.

## SAML

Security Assertion Markup Language là một chuẩn mở cho phép các client chia sẻ thông tin bảo mật về định danh, xác thực và quyền hạn giữa các hệ thống khác nhau. SAML được triển khai bằng chuẩn Extensible Markup Language (XML) để chia sẻ dữ liệu.

SAML đặc biệt cho phép liên kết định danh (identity federation), giúp identity provider (IdP) có thể chuyển các danh tính đã xác thực và thuộc tính của chúng đến service provider một cách liền mạch và an toàn.

## SSO hoạt động như thế nào?

Bây giờ, hãy thảo luận cách Single Sign-On hoạt động:

![sso](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/single-sign-on/sso.png)

1. Người dùng yêu cầu một tài nguyên từ ứng dụng mong muốn.
2. Ứng dụng chuyển hướng người dùng đến Identity Provider (IdP) để xác thực.
3. Người dùng đăng nhập bằng thông tin đăng nhập của mình (thường là tên người dùng và mật khẩu).
4. Identity Provider (IdP) gửi phản hồi Single Sign-On trở lại ứng dụng client.
5. Ứng dụng cấp quyền truy cập cho người dùng.

## SAML so với OAuth 2.0 và OpenID Connect (OIDC)

Có nhiều khác biệt giữa SAML, OAuth và OIDC. SAML dùng XML để truyền thông điệp, trong khi OAuth và OIDC dùng JSON. OAuth mang lại trải nghiệm đơn giản hơn, trong khi SAML hướng đến bảo mật cấp doanh nghiệp.

OAuth và OIDC sử dụng giao tiếp RESTful một cách rộng rãi, đó là lý do các ứng dụng di động và web hiện đại thấy OAuth và OIDC mang lại trải nghiệm người dùng tốt hơn. SAML, ngược lại, đặt một session cookie trong trình duyệt để người dùng truy cập một số trang web nhất định. Cách này rất phù hợp với các khối lượng công việc có thời gian sống ngắn.

OIDC thân thiện với lập trình viên và đơn giản hơn để triển khai, điều này mở rộng các trường hợp sử dụng mà nó có thể được áp dụng. Nó có thể được triển khai từ đầu khá nhanh thông qua các thư viện miễn phí có sẵn trong mọi ngôn ngữ lập trình phổ biến. SAML có thể phức tạp để cài đặt và bảo trì, điều mà chỉ các công ty quy mô lớn mới xử lý tốt.

OpenID Connect về cơ bản là một lớp nằm trên framework OAuth. Do đó, nó có thể cung cấp một lớp phân quyền tích hợp sẵn, yêu cầu người dùng đồng ý với những gì service provider có thể truy cập. Mặc dù SAML cũng có khả năng hỗ trợ luồng đồng ý, nhưng nó đạt được điều này bằng cách lập trình viên mã hóa cứng, chứ không phải là một phần của giao thức.

_Cả hai giao thức xác thực này đều làm tốt việc của chúng. Như mọi khi, phần lớn phụ thuộc vào trường hợp sử dụng cụ thể và đối tượng người dùng mục tiêu của chúng ta._

## Ưu điểm

Sau đây là những lợi ích khi sử dụng Single Sign-On:

- Dễ sử dụng vì người dùng chỉ cần nhớ một bộ thông tin đăng nhập.
- Dễ truy cập mà không cần trải qua quy trình ủy quyền dài dòng.
- Bảo mật và tuân thủ được áp dụng để bảo vệ dữ liệu nhạy cảm.
- Đơn giản hóa việc quản lý, giảm chi phí hỗ trợ IT và thời gian quản trị.

## Nhược điểm

Dưới đây là một số nhược điểm của Single Sign-On:

- Lỗ hổng mật khẩu duy nhất: nếu mật khẩu SSO chính bị lộ, tất cả các ứng dụng được hỗ trợ đều bị xâm phạm.
- Quy trình xác thực bằng Single Sign-On chậm hơn xác thực truyền thống vì mỗi ứng dụng phải yêu cầu SSO provider xác minh.

## Ví dụ

Dưới đây là một số Identity Provider (IdP) thường được sử dụng:

- [Okta](https://www.okta.com)
- [Google](https://cloud.google.com/architecture/identity/single-sign-on)
- [Auth0](https://auth0.com)
- [OneLogin](https://www.onelogin.com)

# SSL, TLS, mTLS

Hãy cùng thảo luận ngắn gọn về một số giao thức bảo mật truyền thông quan trọng như SSL, TLS và mTLS. Tôi cho rằng từ góc nhìn _"bức tranh lớn"_ của system design, chủ đề này không quá quan trọng nhưng vẫn nên biết.

## SSL

SSL là viết tắt của Secure Sockets Layer, và nó là một giao thức để mã hóa và bảo mật các giao tiếp diễn ra trên internet. Nó được phát triển lần đầu vào năm 1995 nhưng từ đó đã bị loại bỏ (deprecated) để thay thế bằng TLS (Transport Layer Security).

### Tại sao vẫn gọi là chứng chỉ SSL nếu nó đã bị deprecated?

Hầu hết các nhà cung cấp chứng chỉ lớn vẫn gọi chứng chỉ là chứng chỉ SSL, đó là lý do quy ước đặt tên này vẫn tồn tại.

### Tại sao SSL lại quan trọng?

Ban đầu, dữ liệu trên web được truyền dưới dạng văn bản thuần (plaintext), bất kỳ ai chặn được thông điệp đều có thể đọc. SSL ra đời để khắc phục vấn đề này và bảo vệ quyền riêng tư của người dùng. Bằng cách mã hóa mọi dữ liệu đi giữa người dùng và web server, SSL cũng ngăn chặn một số loại tấn công mạng bằng cách ngăn kẻ tấn công giả mạo dữ liệu trong quá trình truyền.

## TLS

Transport Layer Security, hay TLS, là một giao thức bảo mật được áp dụng rộng rãi, được thiết kế để tạo điều kiện cho quyền riêng tư và an toàn dữ liệu trong các giao tiếp qua internet. TLS phát triển từ một giao thức mã hóa trước đó là Secure Sockets Layer (SSL). Một trường hợp sử dụng chính của TLS là mã hóa giao tiếp giữa các ứng dụng web và server.

Giao thức TLS đạt được ba thành phần chính:

- **Encryption**: che giấu dữ liệu đang được truyền khỏi bên thứ ba.
- **Authentication**: đảm bảo rằng các bên trao đổi thông tin đúng là những người họ tự nhận.
- **Integrity**: xác minh rằng dữ liệu không bị làm giả hoặc chỉnh sửa.

## mTLS

Mutual TLS, hay mTLS, là một phương pháp xác thực hai chiều. mTLS đảm bảo rằng các bên ở hai đầu của một kết nối mạng đúng là những người họ tự nhận, bằng cách xác minh rằng cả hai đều có đúng private key. Thông tin trong chứng chỉ TLS của mỗi bên cung cấp thêm xác minh.

### Tại sao dùng mTLS?

mTLS giúp đảm bảo rằng lưu lượng giữa client và server là an toàn và đáng tin cậy theo cả hai chiều. Điều này mang lại một lớp bảo mật bổ sung cho người dùng đăng nhập vào mạng hoặc ứng dụng của tổ chức. Nó cũng xác minh các kết nối với thiết bị client không tuân theo quy trình đăng nhập, chẳng hạn như thiết bị Internet of Things (IoT).

Ngày nay, mTLS thường được các microservices hoặc hệ thống phân tán sử dụng trong [mô hình bảo mật zero trust](https://en.wikipedia.org/wiki/Zero_trust_security_model) để xác minh lẫn nhau.

# System Design Interviews

System design là một chủ đề rất rộng và các buổi phỏng vấn system design được thiết kế để đánh giá khả năng đưa ra giải pháp kỹ thuật cho các vấn đề trừu tượng của bạn; vì vậy chúng không nhằm tìm một đáp án cụ thể. Điểm đặc biệt của phỏng vấn system design là tính hai chiều giữa ứng viên và người phỏng vấn.

Kỳ vọng cũng khác nhau rõ rệt ở các cấp bậc kỹ sư khác nhau. Điều này là vì một người có nhiều kinh nghiệm thực tế sẽ tiếp cận vấn đề khác hẳn so với người mới trong ngành. Kết quả là khó có thể đưa ra một chiến lược duy nhất giúp chúng ta giữ được sự ngăn nắp trong buổi phỏng vấn.

Hãy xem một số chiến lược phổ biến cho phỏng vấn system design:

## Làm rõ yêu cầu (Requirements clarifications)

Các câu hỏi system design về bản chất thường mơ hồ hoặc trừu tượng. Việc đặt câu hỏi về phạm vi chính xác của vấn đề và làm rõ các yêu cầu chức năng ngay từ đầu buổi phỏng vấn là điều thiết yếu. Thông thường, yêu cầu được chia thành ba phần:

### Yêu cầu chức năng (Functional requirements)

Đây là các yêu cầu mà người dùng cuối đặc biệt đòi hỏi như những chức năng cơ bản mà hệ thống nên cung cấp. Tất cả các chức năng này nhất thiết phải được đưa vào hệ thống như một phần của hợp đồng.

Ví dụ:

- "Chúng ta cần thiết kế những tính năng nào cho hệ thống này?"
- "Có những trường hợp biên (edge case) nào cần cân nhắc trong thiết kế không?"

### Yêu cầu phi chức năng (Non-functional requirements)

Đây là các ràng buộc về chất lượng mà hệ thống phải thỏa mãn theo hợp đồng dự án. Mức độ ưu tiên hoặc phạm vi triển khai các yếu tố này khác nhau giữa các dự án. Chúng còn được gọi là non-behavioral requirements. Ví dụ: tính di động (portability), khả năng bảo trì (maintainability), độ tin cậy (reliability), khả năng mở rộng (scalability), bảo mật (security), v.v.

Ví dụ:

- "Mỗi yêu cầu nên được xử lý với độ trễ tối thiểu"
- "Hệ thống nên có tính sẵn sàng cao"

### Yêu cầu mở rộng (Extended requirements)

Về cơ bản, đây là các yêu cầu "nên có" có thể nằm ngoài phạm vi của hệ thống.

Ví dụ:

- "Hệ thống của chúng ta có nên ghi nhận metrics và analytics không?"
- "Có cần giám sát sức khỏe và hiệu năng của service không?"

## Ước lượng và ràng buộc (Estimation and Constraints)

Ước lượng quy mô của hệ thống mà chúng ta sẽ thiết kế. Điều quan trọng là đặt các câu hỏi như:

- "Quy mô mong muốn mà hệ thống này cần xử lý là bao nhiêu?"
- "Tỷ lệ đọc/ghi của hệ thống là bao nhiêu?"
- "Có bao nhiêu request mỗi giây?"
- "Cần bao nhiêu dung lượng lưu trữ?"

Những câu hỏi này sẽ giúp chúng ta mở rộng thiết kế sau này.

## Thiết kế data model

Khi đã có các ước lượng, chúng ta có thể bắt đầu định nghĩa database schema. Làm việc này ở giai đoạn đầu buổi phỏng vấn sẽ giúp chúng ta hiểu luồng dữ liệu, vốn là cốt lõi của mọi hệ thống. Ở bước này, về cơ bản chúng ta định nghĩa tất cả các thực thể và mối quan hệ giữa chúng.

- "Có những thực thể khác nhau nào trong hệ thống?"
- "Mối quan hệ giữa các thực thể này là gì?"
- "Chúng ta cần bao nhiêu table?"
- "NoSQL có phải là lựa chọn tốt hơn ở đây không?"

## Thiết kế API

Tiếp theo, chúng ta có thể bắt đầu thiết kế API cho hệ thống. Các API này sẽ giúp định nghĩa rõ ràng những kỳ vọng đối với hệ thống. Chúng ta không cần viết bất kỳ code nào, chỉ cần một interface đơn giản mô tả các yêu cầu API như tham số, hàm, class, kiểu dữ liệu, thực thể, v.v.

Ví dụ:

```tsx
createUser(name: string, email: string): User
```

Nên giữ interface càng đơn giản càng tốt và quay lại sau khi đề cập đến các yêu cầu mở rộng.

## Thiết kế thành phần mức cao (High-level component design)

Bây giờ chúng ta đã thiết lập data model và thiết kế API, đã đến lúc xác định các thành phần hệ thống (như Load Balancer, API Gateway, v.v.) cần thiết để giải quyết vấn đề và phác thảo thiết kế đầu tiên cho hệ thống.

- "Thiết kế kiến trúc monolithic hay microservices là tốt nhất?"
- "Nên dùng loại database nào?"

Khi đã có một sơ đồ cơ bản, chúng ta có thể bắt đầu thảo luận với người phỏng vấn về cách hệ thống sẽ hoạt động từ góc nhìn của client.

## Thiết kế chi tiết (Detailed design)

Bây giờ là lúc đi sâu vào chi tiết các thành phần chính của hệ thống mà chúng ta đã thiết kế. Như mọi khi, hãy thảo luận với người phỏng vấn xem thành phần nào có thể cần cải tiến thêm.

Đây là cơ hội tốt để thể hiện kinh nghiệm của bạn trong các lĩnh vực chuyên môn. Trình bày các cách tiếp cận khác nhau, ưu điểm và nhược điểm. Giải thích các quyết định thiết kế và chứng minh bằng ví dụ. Đây cũng là thời điểm tốt để thảo luận về các tính năng bổ sung mà hệ thống có thể hỗ trợ, tuy nhiên phần này là tùy chọn.

- "Chúng ta nên phân vùng dữ liệu như thế nào?"
- "Còn về việc phân phối tải thì sao?"
- "Có nên dùng cache không?"
- "Chúng ta sẽ xử lý thế nào khi lưu lượng tăng đột biến?"

Ngoài ra, hãy cố gắng đừng quá cứng nhắc về một số công nghệ nhất định; những câu như "Tôi tin rằng NoSQL database tốt hơn, SQL database không thể mở rộng" thể hiện không tốt. Là người đã phỏng vấn rất nhiều ứng viên qua nhiều năm, lời khuyên của tôi là hãy khiêm tốn về những gì bạn biết và không biết. Hãy dùng kiến thức sẵn có kèm ví dụ để đi qua phần này của buổi phỏng vấn.

## Xác định và giải quyết các điểm nghẽn (bottleneck)

Cuối cùng, đã đến lúc thảo luận về các điểm nghẽn và cách giảm thiểu chúng. Dưới đây là một số câu hỏi quan trọng nên đặt ra:

- "Chúng ta có đủ database replica không?"
- "Có điểm lỗi đơn lẻ nào không?"
- "Có cần database sharding không?"
- "Làm thế nào để hệ thống của chúng ta vững chắc hơn?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"

Hãy chắc chắn đọc engineering blog của công ty bạn đang phỏng vấn. Điều này sẽ giúp bạn hiểu được họ đang dùng technology stack nào và những vấn đề nào quan trọng với họ.

# URL Shortener

Hãy cùng thiết kế một URL shortener, tương tự các dịch vụ như [Bitly](https://bitly.com), [TinyURL](https://tinyurl.com/app).

## URL Shortener là gì?

Dịch vụ URL shortener tạo một alias hoặc một URL ngắn cho một URL dài. Người dùng được chuyển hướng đến URL gốc khi họ truy cập các liên kết ngắn này.

Ví dụ, URL dài sau đây có thể được đổi thành một URL ngắn hơn.

**Long URL**: [https://karanpratapsingh.com/courses/system-design/url-shortener](https://karanpratapsingh.com/courses/system-design/url-shortener)

**Short URL**: [https://bit.ly/3I71d3o](https://bit.ly/3I71d3o)

## Tại sao cần URL shortener?

URL shortener nhìn chung tiết kiệm không gian khi chúng ta chia sẻ URL. Người dùng cũng ít có khả năng gõ sai các URL ngắn hơn. Hơn nữa, chúng ta còn có thể tối ưu liên kết trên nhiều thiết bị, điều này cho phép theo dõi từng liên kết riêng lẻ.

## Yêu cầu

Hệ thống rút gọn URL của chúng ta cần đáp ứng các yêu cầu sau:

### Yêu cầu chức năng (Functional requirements)

- Với một URL đã cho, service của chúng ta phải tạo ra một alias _ngắn hơn và duy nhất_ cho nó.
- Người dùng nên được chuyển hướng đến URL gốc khi họ truy cập liên kết ngắn.
- Các liên kết nên hết hạn sau một khoảng thời gian mặc định.

### Yêu cầu phi chức năng (Non-functional requirements)

- Tính sẵn sàng cao với độ trễ tối thiểu.
- Hệ thống phải có khả năng mở rộng và hiệu quả.

### Yêu cầu mở rộng (Extended requirements)

- Ngăn chặn việc lạm dụng dịch vụ.
- Ghi nhận analytics và metrics cho các lượt chuyển hướng.

## Ước lượng và ràng buộc

Hãy bắt đầu với phần ước lượng và ràng buộc.

_Lưu ý: Hãy chắc chắn kiểm tra lại mọi giả định về quy mô hoặc lưu lượng với người phỏng vấn._

### Lưu lượng

Đây sẽ là một hệ thống thiên về đọc (read-heavy), vì vậy hãy giả định tỷ lệ đọc/ghi là `100:1` với 100 triệu liên kết được tạo mỗi tháng.

**Số lượt đọc/ghi mỗi tháng**

Với số lượt đọc mỗi tháng:

$$
100 \times 100 \space million = 10 \space billion/month
$$

Tương tự với số lượt ghi:

$$
1 \times 100 \space million = 100 \space million/month
$$

**Requests Per Second (RPS) của hệ thống sẽ là bao nhiêu?**

100 triệu request mỗi tháng tương đương với 40 request mỗi giây.

$$
\frac{100 \space million}{(30 \space days \times 24 \space hrs \times 3600 \space seconds)} = \sim 40 \space URLs/second
$$

Và với tỷ lệ đọc/ghi `100:1`, số lượt chuyển hướng sẽ là:

$$
100 \times 40 \space URLs/second = 4000 \space requests/second
$$

### Bandwidth

Vì chúng ta dự kiến khoảng 40 URL mỗi giây, và giả sử mỗi request có kích thước 500 byte, tổng dữ liệu đi vào cho các request ghi sẽ là:

$$
40 \times 500 \space bytes = 20 \space KB/second
$$

Tương tự, với các request đọc, vì chúng ta dự kiến khoảng 4K lượt chuyển hướng, tổng dữ liệu đi ra sẽ là:

$$
4000 \space URLs/second \times 500 \space bytes = \sim 2 \space MB/second
$$

### Storage

Về lưu trữ, chúng ta giả định lưu mỗi liên kết hoặc bản ghi trong database trong 10 năm. Vì dự kiến có khoảng 100M request mới mỗi tháng, tổng số bản ghi cần lưu sẽ là:

$$
100 \space million \times 10\space years \times 12 \space months = 12 \space billion
$$

Như trước, nếu giả định mỗi bản ghi được lưu có kích thước khoảng 500 byte, chúng ta sẽ cần khoảng 6TB dung lượng lưu trữ:

$$
12 \space billion \times 500 \space bytes = 6 \space TB
$$

### Cache

Đối với caching, chúng ta sẽ áp dụng [nguyên lý Pareto](https://en.wikipedia.org/wiki/Pareto_principle), còn gọi là quy tắc 80/20. Điều này có nghĩa là 80% request nhắm vào 20% dữ liệu, vì vậy chúng ta có thể cache khoảng 20% request.

Vì nhận khoảng 4K request đọc hoặc chuyển hướng mỗi giây, điều này tương đương với 350M request mỗi ngày.

$$
4000 \space URLs/second \times 24 \space hours \times 3600 \space seconds = \sim 350 \space million \space requests/day
$$

Do đó, chúng ta sẽ cần khoảng 35GB bộ nhớ mỗi ngày.

$$
20 \space percent \times 350 \space million \times 500 \space bytes = 35 \space GB/day
$$

### Ước lượng mức cao

Dưới đây là ước lượng mức cao của chúng ta:

| Loại                  | Ước lượng  |
| --------------------- | ---------- |
| Writes (URL mới)      | 40/s       |
| Reads (Chuyển hướng)  | 4K/s       |
| Bandwidth (Đi vào)    | 20 KB/s    |
| Bandwidth (Đi ra)     | 2 MB/s     |
| Storage (10 năm)      | 6 TB       |
| Memory (Caching)      | ~35 GB/ngày |

## Data model design

Tiếp theo, chúng ta sẽ tập trung vào thiết kế data model. Đây là database schema của chúng ta:

![url-shortener-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-datamodel.png)

Ban đầu, chúng ta có thể bắt đầu chỉ với hai table:

**users**

Lưu thông tin chi tiết của người dùng như `name`, `email`, `createdAt`, v.v.

**urls**

Chứa các thuộc tính của URL ngắn mới như `expiration`, `hash`, `originalURL`, và `userID` của người dùng đã tạo URL ngắn. Chúng ta cũng có thể dùng cột `hash` làm [index](https://karanpratapsingh.com/courses/system-design/indexes) để cải thiện hiệu năng truy vấn.

### Nên dùng loại database nào?

Vì dữ liệu không có quan hệ chặt chẽ, các NoSQL database như [Amazon DynamoDB](https://aws.amazon.com/dynamodb), [Apache Cassandra](https://cassandra.apache.org/_/index.html), hoặc [MongoDB](https://www.mongodb.com) sẽ là lựa chọn tốt hơn ở đây. Nếu chúng ta quyết định dùng SQL database thì có thể dùng các dịch vụ như [Azure SQL Database](https://azure.microsoft.com/en-in/products/azure-sql/database) hoặc [Amazon RDS](https://aws.amazon.com/rds).

_Để biết thêm chi tiết, xem [SQL vs NoSQL](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases)._

## API design

Hãy thực hiện một thiết kế API cơ bản cho các service của chúng ta:

### Create URL

API này nên tạo một URL ngắn mới trong hệ thống khi được cung cấp một URL gốc.

```tsx
createURL(apiKey: string, originalURL: string, expiration?: Date): string
```

**Parameters**

API Key (`string`): API key do người dùng cung cấp.

Original URL (`string`): URL gốc cần rút gọn.

Expiration (`Date`): Ngày hết hạn của URL mới _(tùy chọn)_.

**Returns**

Short URL (`string`): URL ngắn mới được tạo.

### Get URL

API này nên lấy URL gốc từ một URL ngắn cho trước.

```tsx
getURL(apiKey: string, shortURL: string): string
```

**Parameters**

API Key (`string`): API key do người dùng cung cấp.

Short URL (`string`): URL ngắn được ánh xạ đến URL gốc.

**Returns**

Original URL (`string`): URL gốc cần lấy.

### Delete URL

API này nên xóa một shortURL cho trước khỏi hệ thống.

```tsx
deleteURL(apiKey: string, shortURL: string): boolean
```

**Parameters**

API Key (`string`): API key do người dùng cung cấp.

Short URL (`string`): URL ngắn cần xóa.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Tại sao cần API key?

Như bạn có thể đã nhận ra, chúng ta dùng API key để ngăn chặn việc lạm dụng các service. Dùng API key này, chúng ta có thể giới hạn người dùng ở một số request nhất định mỗi giây hoặc mỗi phút. Đây là thực hành khá chuẩn cho các API dành cho lập trình viên và sẽ đáp ứng yêu cầu mở rộng của chúng ta.

## High-level design

Bây giờ hãy thực hiện thiết kế mức cao cho hệ thống.

### URL Encoding

Mục tiêu chính của hệ thống là rút gọn một URL cho trước, hãy xem các cách tiếp cận khác nhau:

**Base62 Approach**

Trong cách tiếp cận này, chúng ta có thể mã hóa URL gốc bằng [Base62](https://en.wikipedia.org/wiki/Base62), gồm các chữ cái viết hoa A-Z, chữ cái viết thường a-z và các chữ số 0-9.

$$
Number \space of \space URLs = 62^N
$$

Trong đó,

`N`: Số ký tự của URL được tạo ra.

Vì vậy, nếu muốn tạo một URL dài 7 ký tự, chúng ta sẽ tạo được khoảng 3.5 nghìn tỷ URL khác nhau.

$$
\begin{gather*}
62^5 = \sim 916 \space million \space URLs \\
62^6 = \sim 56.8 \space billion \space URLs \\
62^7 = \sim 3.5 \space trillion \space URLs
\end{gather*}
$$

Đây là giải pháp đơn giản nhất ở đây, nhưng nó không đảm bảo các key không trùng lặp hoặc chống va chạm (collision-resistant).

**MD5 Approach**

[Thuật toán MD5 message-digest](https://en.wikipedia.org/wiki/MD5) là một hàm hash được sử dụng rộng rãi, tạo ra giá trị hash 128-bit (hay 32 chữ số thập lục phân). Chúng ta có thể dùng 32 chữ số thập lục phân này để tạo URL dài 7 ký tự.

$$
MD5(original\_url) \rightarrow base62encode \rightarrow hash
$$

Tuy nhiên, điều này tạo ra một vấn đề mới cho chúng ta, đó là trùng lặp và va chạm (collision). Chúng ta có thể thử tính lại hash cho đến khi tìm được một giá trị duy nhất, nhưng điều đó sẽ làm tăng overhead cho hệ thống. Tốt hơn là nên tìm các cách tiếp cận có khả năng mở rộng hơn.

**Counter Approach**

Trong cách tiếp cận này, chúng ta bắt đầu với một server duy nhất để duy trì số lượng key đã được tạo. Khi service nhận được yêu cầu, nó có thể gọi đến bộ đếm, bộ đếm trả về một số duy nhất và tăng giá trị của chính nó. Khi có yêu cầu tiếp theo, bộ đếm lại trả về một số duy nhất khác, và quá trình này tiếp tục.

$$
Counter(0-3.5 \space trillion) \rightarrow base62encode \rightarrow hash
$$

Vấn đề của cách tiếp cận này là nó có thể nhanh chóng trở thành một điểm lỗi duy nhất (single point of failure). Và nếu chạy nhiều instance của bộ đếm, chúng ta có thể gặp va chạm vì về bản chất đây là một hệ thống phân tán.

Để giải quyết vấn đề này, chúng ta có thể dùng một trình quản lý hệ thống phân tán như [Zookeeper](https://zookeeper.apache.org), công cụ có thể cung cấp đồng bộ hóa phân tán. Zookeeper có thể duy trì nhiều dải (range) cho các server của chúng ta.

$$
\begin{align*}
& Range \space 1: \space 1 \rightarrow 1,000,000 \\
& Range \space 2: \space 1,000,001 \rightarrow 2,000,000 \\
& Range \space 3: \space 2,000,001 \rightarrow 3,000,000 \\
& ...
\end{align*}
$$

Khi một server đạt đến dải tối đa, Zookeeper sẽ cấp một dải bộ đếm chưa dùng cho server mới. Cách tiếp cận này có thể đảm bảo các URL không trùng lặp và chống va chạm. Ngoài ra, chúng ta có thể chạy nhiều instance của Zookeeper để loại bỏ điểm lỗi duy nhất.

### Key Generation Service (KGS)

Như đã thảo luận, việc tạo một key duy nhất ở quy mô lớn mà không bị trùng lặp và va chạm có thể là một thách thức. Để giải quyết vấn đề này, chúng ta có thể tạo một Key Generation Service (KGS) độc lập, tạo sẵn các key duy nhất và lưu chúng trong một database riêng để dùng sau. Cách tiếp cận này có thể giúp mọi việc đơn giản hơn cho chúng ta.

**Làm thế nào để xử lý truy cập đồng thời?**

Khi một key đã được dùng, chúng ta có thể đánh dấu nó trong database để đảm bảo không tái sử dụng, tuy nhiên, nếu có nhiều instance server đọc dữ liệu đồng thời, hai hoặc nhiều server có thể cùng cố gắng dùng một key.

Cách đơn giản nhất để giải quyết vấn đề này là lưu key trong hai table. Ngay khi một key được dùng, chúng ta chuyển nó sang một table riêng với cơ chế locking phù hợp. Ngoài ra, để cải thiện hiệu năng đọc, chúng ta có thể giữ một số key trong bộ nhớ.

**Ước lượng database của KGS**

Theo thảo luận của chúng ta, có thể tạo tối đa khoảng ~56.8 tỷ key duy nhất dài 6 ký tự, dẫn đến việc chúng ta phải lưu trữ 300 GB key.

$$
6 \space characters \times 56.8 \space billion = \sim 390 \space GB
$$

Mặc dù 390 GB có vẻ lớn cho trường hợp sử dụng đơn giản này, cần nhớ rằng đây là dung lượng cho toàn bộ vòng đời của service, và kích thước database key sẽ không tăng như database chính.

### Caching

Bây giờ, hãy nói về [caching](https://karanpratapsingh.com/courses/system-design/caching). Theo ước lượng của chúng ta, sẽ cần khoảng ~35 GB bộ nhớ mỗi ngày để cache 20% các request đến service. Với trường hợp sử dụng này, chúng ta có thể dùng máy chủ [Redis](https://redis.io) hoặc [Memcached](https://memcached.org) đặt cạnh API server.

_Để biết thêm chi tiết, xem [caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Design

Bây giờ khi đã xác định một số thành phần cốt lõi, hãy thực hiện bản nháp đầu tiên của thiết kế hệ thống.

![url-shortener-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-basic-design.png)

Cách hoạt động như sau:

**Tạo URL mới**

1. Khi người dùng tạo URL mới, API server của chúng ta yêu cầu một key duy nhất mới từ Key Generation Service (KGS).
2. Key Generation Service cung cấp một key duy nhất cho API server và đánh dấu key đó là đã sử dụng.
3. API server ghi mục URL mới vào database và cache.
4. Service của chúng ta trả về phản hồi HTTP 201 (Created) cho người dùng.

**Truy cập URL**

1. Khi client truy cập một URL ngắn, yêu cầu được gửi đến các API server.
2. Yêu cầu trước tiên đi đến cache, nếu không tìm thấy mục trong cache thì nó được lấy từ database và một phản hồi HTTP 301 (Redirect) được gửi đến URL gốc.
3. Nếu vẫn không tìm thấy key trong database, một lỗi HTTP 404 (Not found) được gửi đến người dùng.

## Detailed design

Đã đến lúc thảo luận các chi tiết cụ thể hơn của thiết kế.

### Data Partitioning

Để mở rộng các database theo chiều ngang, chúng ta cần phân vùng dữ liệu. Horizontal partitioning (hay [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) có thể là một bước đầu tốt. Chúng ta có thể dùng các sơ đồ phân vùng như:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

Các cách tiếp cận trên vẫn có thể gây phân phối dữ liệu và tải không đều, chúng ta có thể giải quyết điều này bằng [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_Để biết thêm chi tiết, xem [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) và [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Database cleanup

Đây là một bước bảo trì cho các service và phụ thuộc vào việc chúng ta giữ lại các mục đã hết hạn hay xóa chúng. Nếu quyết định xóa các mục hết hạn, chúng ta có thể làm theo hai cách:

**Active cleanup**

Với active cleanup, chúng ta sẽ chạy một service dọn dẹp riêng, định kỳ xóa các liên kết đã hết hạn khỏi storage và cache. Đây sẽ là một service rất nhẹ, giống như một [cron job](https://en.wikipedia.org/wiki/Cron).

**Passive cleanup**

Với passive cleanup, chúng ta có thể xóa mục khi người dùng cố truy cập một liên kết đã hết hạn. Điều này đảm bảo việc dọn dẹp database và cache diễn ra theo kiểu lazy.

### Cache

Bây giờ hãy nói về [caching](https://karanpratapsingh.com/courses/system-design/caching).

**Nên dùng chính sách loại bỏ cache nào?**

Như đã thảo luận trước đó, chúng ta có thể dùng các giải pháp như [Redis](https://redis.io) hoặc [Memcached](https://memcached.org) và cache 20% lưu lượng hằng ngày, nhưng chính sách loại bỏ cache nào sẽ phù hợp nhất với nhu cầu của chúng ta?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) có thể là một chính sách tốt cho hệ thống này. Theo chính sách này, key ít được sử dụng gần đây nhất sẽ bị loại bỏ trước.

**Xử lý cache miss như thế nào?**

Bất cứ khi nào có cache miss, server có thể truy cập trực tiếp database và cập nhật cache với các mục mới.

### Metrics và Analytics

Ghi nhận analytics và metrics là một trong các yêu cầu mở rộng của chúng ta. Chúng ta có thể lưu và cập nhật metadata như quốc gia của người truy cập, nền tảng, số lượt xem, v.v. cùng với mục URL trong database.

### Security

Về bảo mật, chúng ta có thể đưa vào URL riêng tư (private URL) và cơ chế phân quyền. Một table riêng có thể được dùng để lưu các user id có quyền truy cập một URL cụ thể. Nếu người dùng không có quyền phù hợp, chúng ta có thể trả về lỗi HTTP 401 (Unauthorized).

Chúng ta cũng có thể dùng [API Gateway](https://karanpratapsingh.com/courses/system-design/api-gateway) vì nó hỗ trợ sẵn các khả năng như phân quyền, rate limiting và load balancing.

## Xác định và giải quyết các điểm nghẽn

![url-shortener-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-advanced-design.png)

Hãy xác định và giải quyết các điểm nghẽn như điểm lỗi đơn lẻ trong thiết kế:

- "Điều gì xảy ra nếu API service hoặc Key Generation Service bị crash?"
- "Chúng ta sẽ phân phối lưu lượng giữa các thành phần như thế nào?"
- "Làm thế nào để giảm tải cho database?"
- "Điều gì xảy ra nếu key database mà KGS sử dụng bị lỗi?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"

Để làm cho hệ thống kiên cường hơn, chúng ta có thể làm những việc sau:

- Chạy nhiều instance của Server và Key Generation Service.
- Đưa [load balancer](https://karanpratapsingh.com/courses/system-design/load-balancing) vào giữa client, server, database và cache server.
- Dùng nhiều read replica cho database vì đây là hệ thống thiên về đọc.
- Có một standby replica cho key database phòng khi nó bị lỗi.
- Nhiều instance và replica cho distributed cache.

# WhatsApp

Hãy thiết kế một dịch vụ nhắn tin tức thời giống [WhatsApp](https://whatsapp.com), tương tự các dịch vụ như [Facebook Messenger](https://www.messenger.com) và [WeChat](https://www.wechat.com).

## WhatsApp là gì?

WhatsApp là ứng dụng trò chuyện cung cấp dịch vụ nhắn tin tức thời cho người dùng. Đây là một trong những ứng dụng di động được sử dụng nhiều nhất trên hành tinh, kết nối hơn 2 tỷ người dùng tại hơn 180 quốc gia. WhatsApp cũng có sẵn trên web.

## Yêu cầu

Hệ thống của chúng ta nên đáp ứng các yêu cầu sau:

### Yêu cầu chức năng (Functional requirements)

- Hỗ trợ chat một-một.
- Chat nhóm (tối đa 100 người).
- Hỗ trợ chia sẻ tệp (hình ảnh, video, v.v.).

### Yêu cầu phi chức năng (Non-functional requirements)

- Tính sẵn sàng cao với độ trễ tối thiểu.
- Hệ thống phải có khả năng mở rộng và hiệu quả.

### Yêu cầu mở rộng (Extended requirements)

- Biên nhận đã gửi, đã nhận và đã đọc của tin nhắn.
- Hiển thị thời gian truy cập gần nhất (last seen) của người dùng.
- Push notification.

## Ước lượng và ràng buộc

Hãy bắt đầu với phần ước lượng và ràng buộc.

_Lưu ý: Hãy chắc chắn kiểm tra lại mọi giả định về quy mô hoặc lưu lượng với người phỏng vấn._

### Lưu lượng

Giả sử chúng ta có 50 triệu người dùng hoạt động hằng ngày (DAU), và trung bình mỗi người dùng gửi ít nhất 10 tin nhắn đến 4 người khác nhau mỗi ngày. Điều này cho chúng ta 2 tỷ tin nhắn mỗi ngày.

$$
50 \space million \times 40 \space messages = 2 \space billion/day
$$

Tin nhắn cũng có thể chứa media như hình ảnh, video hoặc các tệp khác. Chúng ta có thể giả định 5 phần trăm tin nhắn là tệp media do người dùng chia sẻ, tức là thêm 100 triệu tệp cần lưu trữ.

$$
5 \space percent \times 2 \space billion = 100 \space million/day
$$

**Requests Per Second (RPS) của hệ thống sẽ là bao nhiêu?**

2 tỷ request mỗi ngày tương đương với 24K request mỗi giây.

$$
\frac{2 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 24K \space requests/second
$$

### Lưu trữ

Nếu giả sử mỗi tin nhắn trung bình có kích thước 100 byte, chúng ta sẽ cần khoảng 200 GB dung lượng database mỗi ngày.

$$
2 \space billion \times 100 \space bytes = \sim 200 \space GB/day
$$

Theo yêu cầu, chúng ta cũng biết khoảng 5 phần trăm tin nhắn mỗi ngày (100 triệu) là tệp media. Nếu giả sử mỗi tệp có kích thước trung bình 100 KB, chúng ta sẽ cần 10 TB lưu trữ mỗi ngày.

$$
100 \space million \times 100 \space KB = 10 \space TB/day
$$

Và trong 10 năm, chúng ta sẽ cần khoảng 38 PB lưu trữ.

$$
(10 \space TB + 0.2 \space TB) \times 10 \space years \times 365 \space days = \sim 38 \space PB
$$

### Băng thông

Vì hệ thống xử lý 10.2 TB lưu lượng đi vào mỗi ngày, chúng ta sẽ cần băng thông tối thiểu khoảng 120 MB mỗi giây.

$$
\frac{10.2 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 120 \space MB/second
$$

### Ước lượng mức cao

Dưới đây là ước lượng mức cao của chúng ta:

| Loại                          | Ước lượng  |
| ----------------------------- | ---------- |
| Người dùng hoạt động hằng ngày (DAU) | 50 triệu |
| Requests per second (RPS)     | 24K/s      |
| Lưu trữ (mỗi ngày)            | ~10.2 TB   |
| Lưu trữ (10 năm)              | ~38 PB     |
| Băng thông                    | ~120 MB/s  |

## Data model design

Đây là data model tổng quát phản ánh các yêu cầu của chúng ta.

![whatsapp-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-datamodel.png)

Chúng ta có các table sau:

**users**

Table này chứa thông tin của người dùng như `name`, `phoneNumber` và các chi tiết khác.

**messages**

Đúng như tên gọi, table này lưu tin nhắn với các thuộc tính như `type` (text, image, video, v.v.), `content`, và timestamp cho việc gửi tin nhắn. Tin nhắn cũng sẽ có `chatID` hoặc `groupID` tương ứng.

**chats**

Table này về cơ bản biểu diễn một cuộc chat riêng tư giữa hai người dùng và có thể chứa nhiều tin nhắn.

**users_chats**

Table này ánh xạ người dùng và chat vì nhiều người dùng có thể có nhiều chat (quan hệ N:M) và ngược lại.

**groups**

Table này biểu diễn một nhóm gồm nhiều người dùng.

**users_groups**

Table này ánh xạ người dùng và nhóm vì nhiều người dùng có thể thuộc nhiều nhóm (quan hệ N:M) và ngược lại.

### Nên dùng loại database nào?

Mặc dù data model có vẻ khá quan hệ, chúng ta không nhất thiết phải lưu mọi thứ trong một database duy nhất, vì điều này có thể hạn chế khả năng mở rộng và nhanh chóng trở thành điểm nghẽn.

Chúng ta sẽ chia dữ liệu giữa các service khác nhau, mỗi service sở hữu một table cụ thể. Sau đó, chúng ta có thể dùng một relational database như [PostgreSQL](https://www.postgresql.org) hoặc một NoSQL database phân tán như [Apache Cassandra](https://cassandra.apache.org/_/index.html) cho trường hợp sử dụng này.

## API design

Hãy thực hiện một thiết kế API cơ bản cho các service của chúng ta:

### Lấy tất cả chat hoặc nhóm

API này sẽ lấy tất cả chat hoặc nhóm của một `userID` cho trước.

```tsx
getAll(userID: UUID): Chat[] | Group[]
```

**Parameters**

User ID (`UUID`): ID của người dùng hiện tại.

**Returns**

Result (`Chat[] | Group[]`): Tất cả chat và nhóm mà người dùng là thành viên.

### Lấy tin nhắn

Lấy tất cả tin nhắn của một người dùng dựa trên `channelID` (ID của chat hoặc nhóm).

```tsx
getMessages(userID: UUID, channelID: UUID): Message[]
```

**Parameters**

User ID (`UUID`): ID của người dùng hiện tại.

Channel ID (`UUID`): ID của channel (chat hoặc nhóm) mà tin nhắn cần được lấy.

**Returns**

Messages (`Message[]`): Tất cả tin nhắn trong một chat hoặc nhóm nhất định.

### Gửi tin nhắn

Gửi một tin nhắn từ người dùng đến một channel (chat hoặc nhóm).

```tsx
sendMessage(userID: UUID, channelID: UUID, message: Message): boolean
```

**Parameters**

User ID (`UUID`): ID của người dùng hiện tại.

Channel ID (`UUID`): ID của channel (chat hoặc nhóm) mà người dùng muốn gửi tin nhắn đến.

Message (`Message`): Tin nhắn (văn bản, hình ảnh, video, v.v.) mà người dùng muốn gửi.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Tham gia hoặc rời channel

Cho phép người dùng tham gia hoặc rời khỏi một channel (chat hoặc nhóm).

```tsx
joinGroup(userID: UUID, channelID: UUID): boolean
leaveGroup(userID: UUID, channelID: UUID): boolean
```

**Parameters**

User ID (`UUID`): ID của người dùng hiện tại.

Channel ID (`UUID`): ID của channel (chat hoặc nhóm) mà người dùng muốn tham gia hoặc rời khỏi.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

## High-level design

Bây giờ hãy thực hiện thiết kế mức cao cho hệ thống.

### Architecture

Chúng ta sẽ dùng [kiến trúc microservices](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) vì nó giúp mở rộng theo chiều ngang và tách rời các service dễ dàng hơn. Mỗi service sẽ sở hữu data model riêng của nó. Hãy thử chia hệ thống thành một số service cốt lõi.

**User Service**

Đây là service dựa trên HTTP, xử lý các vấn đề liên quan đến người dùng như xác thực và thông tin người dùng.

**Chat Service**

Chat service sẽ dùng WebSockets để thiết lập kết nối với client nhằm xử lý chức năng liên quan đến tin nhắn chat và nhóm. Chúng ta cũng có thể dùng cache để theo dõi tất cả các kết nối đang hoạt động, giống như session, giúp xác định người dùng có đang online hay không.

**Notification Service**

Service này chỉ đơn giản gửi push notification đến người dùng. Nó sẽ được thảo luận chi tiết riêng.

**Presence Service**

Presence service sẽ theo dõi trạng thái _last seen_ của tất cả người dùng. Nó sẽ được thảo luận chi tiết riêng.

**Media service**

Service này sẽ xử lý việc tải lên media (hình ảnh, video, tệp, v.v.). Nó sẽ được thảo luận chi tiết riêng.

**Còn giao tiếp giữa các service và service discovery thì sao?**

Vì kiến trúc của chúng ta dựa trên microservices, các service cũng sẽ giao tiếp với nhau. Nói chung, REST hoặc HTTP hoạt động tốt, nhưng chúng ta có thể cải thiện hiệu năng hơn nữa bằng [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc), vốn nhẹ và hiệu quả hơn.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) là một việc khác mà chúng ta phải tính đến. Chúng ta cũng có thể dùng service mesh, cho phép giao tiếp giữa các service riêng lẻ được quản lý, có thể quan sát và an toàn.

_Lưu ý: Tìm hiểu thêm về [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) và cách chúng so sánh với nhau._

### Real-time messaging

Làm thế nào để gửi và nhận tin nhắn một cách hiệu quả? Chúng ta có hai lựa chọn khác nhau:

**Pull model**

Client có thể định kỳ gửi yêu cầu HTTP đến server để kiểm tra xem có tin nhắn mới hay không. Điều này có thể đạt được bằng các kỹ thuật như [Long polling](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling).

**Push model**

Client mở một kết nối sống lâu với server, và khi có dữ liệu mới, dữ liệu sẽ được đẩy đến client. Chúng ta có thể dùng [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) hoặc [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) cho việc này.

Cách tiếp cận pull model không có khả năng mở rộng vì nó tạo ra overhead request không cần thiết lên server, và phần lớn thời gian phản hồi sẽ rỗng, gây lãng phí tài nguyên. Để giảm thiểu độ trễ, dùng push model với [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) là lựa chọn tốt hơn, vì khi kết nối với client đang mở, chúng ta có thể đẩy dữ liệu đến client ngay khi nó sẵn sàng mà không có độ trễ. Ngoài ra, WebSockets hỗ trợ giao tiếp full-duplex, khác với [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) vốn chỉ một chiều.

_Lưu ý: Tìm hiểu thêm về [Long polling, WebSockets, Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)._

### Last seen

Để triển khai chức năng last seen, chúng ta có thể dùng cơ chế [heartbeat](<https://en.wikipedia.org/wiki/Heartbeat_(computing)>), trong đó client định kỳ ping server để báo hiệu nó còn hoạt động. Vì điều này cần overhead thấp nhất có thể, chúng ta có thể lưu timestamp hoạt động gần nhất trong cache như sau:

| Key    | Value               |
| ------ | ------------------- |
| User A | 2022-07-01T14:32:50 |
| User B | 2022-07-05T05:10:35 |
| User C | 2022-07-10T04:33:25 |

Như vậy chúng ta sẽ có thời điểm hoạt động gần nhất của người dùng. Chức năng này sẽ do presence service xử lý, kết hợp với [Redis](https://redis.io) hoặc [Memcached](https://memcached.org) làm cache.

Một cách khác để triển khai là theo dõi hành động gần nhất của người dùng: khi hoạt động cuối cùng vượt qua một ngưỡng nhất định, chẳng hạn _"người dùng không thực hiện hành động nào trong 30 giây qua"_, chúng ta có thể hiển thị người dùng là offline và last seen theo timestamp đã ghi nhận gần nhất. Đây là cách tiếp cận cập nhật lười (lazy update) và trong một số trường hợp có thể có lợi hơn so với cơ chế heartbeat.

### Notifications

Khi một tin nhắn được gửi trong chat hoặc nhóm, trước tiên chúng ta sẽ kiểm tra xem người nhận có đang hoạt động hay không, thông tin này có thể được xác định bằng cách xem xét kết nối đang hoạt động và last seen của người dùng.

Nếu người nhận không hoạt động, chat service sẽ thêm một sự kiện vào [message queue](https://karanpratapsingh.com/courses/system-design/message-queues) cùng với metadata bổ sung như nền tảng thiết bị của client, để sau này dùng cho việc định tuyến thông báo đến đúng nền tảng.

Notification service sau đó sẽ tiêu thụ sự kiện từ message queue và chuyển yêu cầu đến [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) hoặc [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications), tùy theo nền tảng thiết bị của client (Android, iOS, web, v.v.). Chúng ta cũng có thể bổ sung hỗ trợ email và SMS.

**Tại sao chúng ta dùng message queue?**

Vì hầu hết message queue cung cấp thứ tự theo nỗ lực tốt nhất (best-effort ordering), đảm bảo thông điệp nhìn chung được gửi theo đúng thứ tự gửi, và mỗi thông điệp được gửi ít nhất một lần, đây là phần quan trọng trong chức năng service của chúng ta.

Mặc dù đây có vẻ là một trường hợp sử dụng [publish-subscribe](https://karanpratapsingh.com/courses/system-design/publish-subscribe) cổ điển, nhưng thực ra không hẳn vậy, vì thiết bị di động và trình duyệt đều có cách xử lý push notification riêng. Thông thường, thông báo được xử lý bên ngoài thông qua Firebase Cloud Messaging (FCM) hoặc Apple Push Notification Service (APNS), khác với fan-out tin nhắn thường thấy trong các service backend. Chúng ta có thể dùng các công cụ như [Amazon SQS](https://aws.amazon.com/sqs) hoặc [RabbitMQ](https://www.rabbitmq.com) để hỗ trợ chức năng này.

### Read receipts

Việc xử lý read receipt có thể phức tạp. Với trường hợp này, chúng ta có thể chờ một loại [Acknowledgment (ACK)](<https://en.wikipedia.org/wiki/Acknowledgement_(data_networks)>) từ client để xác định tin nhắn đã được gửi và cập nhật trường `deliveredAt` tương ứng. Tương tự, chúng ta sẽ đánh dấu tin nhắn là đã xem khi người dùng mở chat và cập nhật trường timestamp `seenAt` tương ứng.

### Design

Bây giờ khi đã xác định một số thành phần cốt lõi, hãy thực hiện bản nháp đầu tiên của thiết kế hệ thống.

![whatsapp-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-basic-design.png)

## Detailed design

Đã đến lúc thảo luận chi tiết các quyết định thiết kế của chúng ta.

### Data Partitioning

Để mở rộng các database theo chiều ngang, chúng ta cần phân vùng dữ liệu. Horizontal partitioning (hay [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) có thể là một bước đầu tốt. Chúng ta có thể dùng các sơ đồ phân vùng như:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

Các cách tiếp cận trên vẫn có thể gây phân phối dữ liệu và tải không đều, chúng ta có thể giải quyết bằng [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_Để biết thêm chi tiết, xem [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) và [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Caching

Trong ứng dụng nhắn tin, chúng ta phải cẩn thận khi dùng cache vì người dùng mong đợi dữ liệu mới nhất, nhưng nhiều người dùng sẽ yêu cầu cùng các tin nhắn, đặc biệt trong chat nhóm. Vì vậy, để tránh các đợt tăng đột biến lưu lượng làm quá tải tài nguyên, chúng ta có thể cache các tin nhắn cũ hơn.

Một số chat nhóm có thể có hàng nghìn tin nhắn, và việc gửi tất cả qua mạng sẽ rất kém hiệu quả. Để cải thiện hiệu quả, chúng ta có thể thêm phân trang (pagination) vào các API của hệ thống. Quyết định này sẽ hữu ích cho người dùng có băng thông mạng hạn chế, vì họ sẽ không phải tải các tin nhắn cũ trừ khi được yêu cầu.

**Nên dùng chính sách loại bỏ cache nào?**

Chúng ta có thể dùng các giải pháp như [Redis](https://redis.io) hoặc [Memcached](https://memcached.org) và cache 20% lưu lượng hằng ngày, nhưng chính sách loại bỏ cache nào sẽ phù hợp nhất với nhu cầu của chúng ta?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) có thể là một chính sách tốt cho hệ thống này. Theo chính sách này, key ít được sử dụng gần đây nhất sẽ bị loại bỏ trước.

**Xử lý cache miss như thế nào?**

Bất cứ khi nào có cache miss, server có thể truy cập trực tiếp database và cập nhật cache với các mục mới.

_Để biết thêm chi tiết, xem [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Truy cập và lưu trữ media

Như chúng ta biết, phần lớn không gian lưu trữ sẽ được dùng để lưu các tệp media như hình ảnh, video hoặc tệp khác. Media service của chúng ta sẽ xử lý cả việc truy cập lẫn lưu trữ các tệp media của người dùng.

Vậy chúng ta có thể lưu tệp ở quy mô lớn ở đâu? Chính là [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage). Object store chia các tệp dữ liệu thành những phần gọi là object. Sau đó, nó lưu các object này trong một kho lưu trữ duy nhất, kho này có thể trải rộng trên nhiều hệ thống được kết nối mạng. Chúng ta cũng có thể dùng hệ thống lưu trữ tệp phân tán như [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) hoặc [GlusterFS](https://www.gluster.org).

_Thông tin thú vị: WhatsApp xóa media trên server của mình sau khi người dùng đã tải xuống._

Chúng ta có thể dùng các object store như [Amazon S3](https://aws.amazon.com/s3), [Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs), hoặc [Google Cloud Storage](https://cloud.google.com/storage) cho trường hợp sử dụng này.

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) tăng tính sẵn sàng và dự phòng của nội dung, đồng thời giảm chi phí băng thông. Nói chung, các tệp tĩnh như hình ảnh và video được phục vụ từ CDN. Chúng ta có thể dùng các dịch vụ như [Amazon CloudFront](https://aws.amazon.com/cloudfront) hoặc [Cloudflare CDN](https://www.cloudflare.com/cdn) cho trường hợp này.

### API gateway

Vì chúng ta sẽ dùng nhiều giao thức như HTTP, WebSocket, TCP/IP, việc triển khai nhiều load balancer L4 (transport layer) hoặc L7 (application layer) riêng cho từng giao thức sẽ tốn kém. Thay vào đó, chúng ta có thể dùng một [API Gateway](https://karanpratapsingh.com/courses/system-design/api-gateway) hỗ trợ nhiều giao thức mà không gặp vấn đề gì.

API Gateway cũng có thể cung cấp các tính năng khác như xác thực, phân quyền, rate limiting, throttling và API versioning, giúp nâng cao chất lượng dịch vụ của chúng ta.

Chúng ta có thể dùng các dịch vụ như [Amazon API Gateway](https://aws.amazon.com/api-gateway) hoặc [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management) cho trường hợp này.

## Xác định và giải quyết các điểm nghẽn

![whatsapp-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-advanced-design.png)

Hãy xác định và giải quyết các điểm nghẽn như điểm lỗi đơn lẻ trong thiết kế:

- "Điều gì xảy ra nếu một trong các service bị crash?"
- "Chúng ta sẽ phân phối lưu lượng giữa các thành phần như thế nào?"
- "Làm thế nào để giảm tải cho database?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"
- "API Gateway có trở thành điểm lỗi đơn lẻ không?"
- "Làm thế nào để hệ thống thông báo của chúng ta vững chắc hơn?"
- "Làm thế nào để giảm chi phí lưu trữ media?"
- "Chat service có quá nhiều trách nhiệm không?"

Để làm cho hệ thống kiên cường hơn, chúng ta có thể làm những việc sau:

- Chạy nhiều instance của mỗi service.
- Đưa [load balancer](https://karanpratapsingh.com/courses/system-design/load-balancing) vào giữa client, server, database và cache server.
- Dùng nhiều read replica cho database.
- Nhiều instance và replica cho distributed cache.
- Có một standby replica cho API Gateway.
- Việc gửi đúng một lần (exactly once delivery) và thứ tự thông điệp là thách thức trong hệ thống phân tán, chúng ta có thể dùng một [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) chuyên dụng như [Apache Kafka](https://kafka.apache.org) hoặc [NATS](https://nats.io) để làm hệ thống thông báo vững chắc hơn.
- Chúng ta có thể bổ sung khả năng xử lý và nén media vào media service để nén các tệp lớn, tương tự WhatsApp, giúp tiết kiệm đáng kể dung lượng lưu trữ và giảm chi phí.
- Chúng ta có thể tạo một group service tách biệt khỏi chat service để tách rời các service hơn nữa.

# Twitter

Hãy thiết kế một dịch vụ mạng xã hội giống [Twitter](https://twitter.com), tương tự các dịch vụ như [Facebook](https://facebook.com), [Instagram](https://instagram.com), v.v.

## Twitter là gì?

Twitter là dịch vụ mạng xã hội nơi người dùng có thể đọc hoặc đăng các tin nhắn ngắn (tối đa 280 ký tự) gọi là tweet. Nó có sẵn trên web và các nền tảng di động như Android và iOS.

## Yêu cầu

Hệ thống của chúng ta nên đáp ứng các yêu cầu sau:

### Yêu cầu chức năng (Functional requirements)

- Có thể đăng tweet mới (có thể là văn bản, hình ảnh, video, v.v.).
- Có thể theo dõi (follow) người dùng khác.
- Có tính năng newsfeed gồm các tweet từ những người mà người dùng đang theo dõi.
- Có thể tìm kiếm tweet.

### Yêu cầu phi chức năng (Non-functional requirements)

- Tính sẵn sàng cao với độ trễ tối thiểu.
- Hệ thống phải có khả năng mở rộng và hiệu quả.

### Yêu cầu mở rộng (Extended requirements)

- Metrics và analytics.
- Chức năng retweet.
- Đánh dấu tweet yêu thích (favorite).

## Ước lượng và ràng buộc

Hãy bắt đầu với phần ước lượng và ràng buộc.

_Lưu ý: Hãy chắc chắn kiểm tra lại mọi giả định về quy mô hoặc lưu lượng với người phỏng vấn._

### Lưu lượng

Đây sẽ là một hệ thống thiên về đọc. Giả sử chúng ta có 1 tỷ người dùng tổng cộng với 200 triệu người dùng hoạt động hằng ngày (DAU), và trung bình mỗi người dùng đăng 5 tweet mỗi ngày. Điều này cho chúng ta 1 tỷ tweet mỗi ngày.

$$
200 \space million \times 5 \space tweets = 1 \space billion/day
$$

Tweet cũng có thể chứa media như hình ảnh hoặc video. Chúng ta có thể giả định 10 phần trăm tweet là tệp media do người dùng chia sẻ, tức là thêm 100 triệu tệp cần lưu trữ.

$$
10 \space percent \times 1 \space billion = 100 \space million/day
$$

**Requests Per Second (RPS) của hệ thống sẽ là bao nhiêu?**

1 tỷ request mỗi ngày tương đương với 12K request mỗi giây.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Lưu trữ

Nếu giả sử mỗi tin nhắn trung bình có kích thước 100 byte, chúng ta sẽ cần khoảng 100 GB dung lượng database mỗi ngày.

$$
1 \space billion \times 100 \space bytes = \sim 100 \space GB/day
$$

Chúng ta cũng biết rằng khoảng 10 phần trăm tin nhắn mỗi ngày (100 triệu) là tệp media theo yêu cầu. Nếu giả sử mỗi tệp có kích thước trung bình 50 KB, chúng ta sẽ cần 5 TB lưu trữ mỗi ngày.

$$
100 \space million \times 50 \space KB = 5 \space TB/day
$$

Và trong 10 năm, chúng ta sẽ cần khoảng 19 PB lưu trữ.

$$
(5 \space TB + 0.1 \space TB) \times 365 \space days \times 10 \space years = \sim 19 \space PB
$$

### Băng thông

Vì hệ thống xử lý 5.1 TB lưu lượng đi vào mỗi ngày, chúng ta sẽ cần băng thông tối thiểu khoảng 60 MB mỗi giây.

$$
\frac{5.1 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 60 \space MB/second
$$

### Ước lượng mức cao

Dưới đây là ước lượng mức cao của chúng ta:

| Loại                          | Ước lượng   |
| ----------------------------- | ----------- |
| Người dùng hoạt động hằng ngày (DAU) | 100 triệu |
| Requests per second (RPS)     | 12K/s       |
| Lưu trữ (mỗi ngày)            | ~5.1 TB     |
| Lưu trữ (10 năm)              | ~19 PB      |
| Băng thông                    | ~60 MB/s    |

## Data model design

Đây là data model tổng quát phản ánh các yêu cầu của chúng ta.

![twitter-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-datamodel.png)

Chúng ta có các table sau:

**users**

Table này chứa thông tin của người dùng như `name`, `email`, `dob`, và các chi tiết khác.

**tweets**

Đúng như tên gọi, table này lưu tweet và các thuộc tính của chúng như `type` (text, image, video, v.v.), `content`, v.v. Chúng ta cũng lưu `userID` tương ứng.

**favorites**

Table này ánh xạ tweet với người dùng cho chức năng đánh dấu tweet yêu thích trong ứng dụng.

**followers**

Table này ánh xạ người theo dõi (followers) và [followees](https://en.wiktionary.org/wiki/followee), vì người dùng có thể theo dõi lẫn nhau (quan hệ N:M).

**feeds**

Table này lưu các thuộc tính của feed cùng với `userID` tương ứng.

**feeds_tweets**

Table này ánh xạ tweet và feed (quan hệ N:M).

### Nên dùng loại database nào?

Mặc dù data model có vẻ khá quan hệ, chúng ta không nhất thiết phải lưu mọi thứ trong một database duy nhất, vì điều này có thể hạn chế khả năng mở rộng và nhanh chóng trở thành điểm nghẽn.

Chúng ta sẽ chia dữ liệu giữa các service khác nhau, mỗi service sở hữu một table cụ thể. Sau đó, chúng ta có thể dùng một relational database như [PostgreSQL](https://www.postgresql.org) hoặc một NoSQL database phân tán như [Apache Cassandra](https://cassandra.apache.org/_/index.html) cho trường hợp sử dụng này.

## API design

Hãy thực hiện một thiết kế API cơ bản cho các service của chúng ta:

### Đăng tweet

API này cho phép người dùng đăng một tweet lên nền tảng.

```tsx
postTweet(userID: UUID, content: string, mediaURL?: string): boolean
```

**Parameters**

User ID (`UUID`): ID của người dùng.

Content (`string`): Nội dung của tweet.

Media URL (`string`): URL của media đính kèm _(tùy chọn)_.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Follow hoặc unfollow một người dùng

API này cho phép người dùng follow hoặc unfollow người dùng khác.

```tsx
follow(followerID: UUID, followeeID: UUID): boolean
unfollow(followerID: UUID, followeeID: UUID): boolean
```

**Parameters**

Follower ID (`UUID`): ID của người dùng hiện tại.

Followee ID (`UUID`): ID của người dùng mà chúng ta muốn follow hoặc unfollow.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Lấy newsfeed

API này trả về tất cả các tweet sẽ được hiển thị trong một newsfeed.

```tsx
getNewsfeed(userID: UUID): Tweet[]
```

**Parameters**

User ID (`UUID`): ID của người dùng.

**Returns**

Tweets (`Tweet[]`): Tất cả các tweet sẽ được hiển thị trong một newsfeed.

## High-level design

Bây giờ hãy thực hiện thiết kế mức cao cho hệ thống.

### Architecture

Chúng ta sẽ dùng [kiến trúc microservices](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) vì nó giúp mở rộng theo chiều ngang và tách rời các service dễ dàng hơn. Mỗi service sẽ sở hữu data model riêng của nó. Hãy thử chia hệ thống thành một số service cốt lõi.

**User Service**

Service này xử lý các vấn đề liên quan đến người dùng như xác thực và thông tin người dùng.

**Newsfeed Service**

Service này sẽ xử lý việc tạo và xuất bản newsfeed của người dùng. Nó sẽ được thảo luận chi tiết riêng.

**Tweet Service**

Tweet service sẽ xử lý các use case liên quan đến tweet như đăng tweet, yêu thích, v.v.

**Search Service**

Service này chịu trách nhiệm xử lý chức năng tìm kiếm. Nó sẽ được thảo luận chi tiết riêng.

**Media service**

Service này sẽ xử lý việc tải lên media (hình ảnh, video, tệp, v.v.). Nó sẽ được thảo luận chi tiết riêng.

**Notification Service**

Service này chỉ đơn giản gửi push notification đến người dùng.

**Analytics Service**

Service này sẽ được dùng cho các use case liên quan đến metrics và analytics.

**Còn giao tiếp giữa các service và service discovery thì sao?**

Vì kiến trúc của chúng ta dựa trên microservices, các service cũng sẽ giao tiếp với nhau. Nói chung, REST hoặc HTTP hoạt động tốt, nhưng chúng ta có thể cải thiện hiệu năng hơn nữa bằng [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc), vốn nhẹ và hiệu quả hơn.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) là một việc khác mà chúng ta phải tính đến. Chúng ta cũng có thể dùng service mesh cho phép giao tiếp giữa các service riêng lẻ được quản lý, có thể quan sát và an toàn.

_Lưu ý: Tìm hiểu thêm về [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) và cách chúng so sánh với nhau._

### Newsfeed

Với newsfeed, có vẻ việc triển khai khá đơn giản, nhưng có rất nhiều yếu tố có thể làm nên hoặc phá hỏng tính năng này. Vì vậy, hãy chia bài toán thành hai phần:

**Generation (Tạo feed)**

Giả sử chúng ta muốn tạo feed cho người dùng A, chúng ta sẽ thực hiện các bước sau:

1. Lấy ID của tất cả người dùng và thực thể (hashtag, chủ đề, v.v.) mà người dùng A theo dõi.
2. Lấy các tweet liên quan cho từng ID đã lấy được.
3. Dùng một thuật toán xếp hạng để sắp xếp các tweet dựa trên các tham số như mức độ liên quan, thời gian, mức tương tác, v.v.
4. Trả dữ liệu tweet đã xếp hạng về cho client theo cách phân trang.

Việc tạo feed là một quy trình tốn nhiều tài nguyên và có thể mất khá nhiều thời gian, đặc biệt với người dùng theo dõi nhiều người. Để cải thiện hiệu năng, feed có thể được tạo trước và lưu trong cache, sau đó chúng ta có một cơ chế định kỳ cập nhật feed và áp dụng thuật toán xếp hạng cho các tweet mới.

**Publishing (Xuất bản)**

Publishing là bước mà dữ liệu feed được đẩy đến từng người dùng cụ thể. Đây có thể là một thao tác khá nặng, vì một người dùng có thể có hàng triệu bạn bè hoặc người theo dõi. Để xử lý việc này, chúng ta có ba cách tiếp cận khác nhau:

- Pull Model (hay Fan-out on load)

![newsfeed-pull-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-pull-model.png)

Khi một người dùng tạo tweet, và một người theo dõi tải lại newsfeed của họ, feed được tạo ra và lưu trong bộ nhớ. Feed mới nhất chỉ được tải khi người dùng yêu cầu. Cách tiếp cận này giảm số lượng thao tác ghi lên database.

Nhược điểm của cách tiếp cận này là người dùng sẽ không thể xem các feed gần đây trừ khi họ "pull" dữ liệu từ server, điều này sẽ làm tăng số lượng thao tác đọc trên server.

- Push Model (hay Fan-out on write)

![newsfeed-push-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-push-model.png)

Trong mô hình này, khi một người dùng tạo tweet, nó được "đẩy" ngay lập tức vào feed của tất cả người theo dõi. Điều này giúp hệ thống không phải duyệt toàn bộ danh sách người theo dõi của một người dùng để kiểm tra cập nhật.

Tuy nhiên, nhược điểm của cách tiếp cận này là nó sẽ làm tăng số lượng thao tác ghi lên database.

- Hybrid Model (Mô hình lai)

Cách tiếp cận thứ ba là mô hình lai giữa pull và push. Nó kết hợp các ưu điểm của hai mô hình trên và cố gắng cung cấp một cách tiếp cận cân bằng giữa hai bên.

Mô hình lai chỉ cho phép những người dùng có ít người theo dõi sử dụng push model. Với những người dùng có nhiều người theo dõi, chẳng hạn như người nổi tiếng, pull model được sử dụng.

### Thuật toán xếp hạng (Ranking Algorithm)

Như đã thảo luận, chúng ta cần một thuật toán xếp hạng để xếp hạng mỗi tweet theo mức độ liên quan với từng người dùng cụ thể.

Ví dụ, Facebook từng sử dụng thuật toán [EdgeRank](https://en.wikipedia.org/wiki/EdgeRank). Ở đó, thứ hạng của mỗi mục feed được mô tả bằng:

$$
Rank = Affinity \times Weight \times Decay
$$

Trong đó,

`Affinity`: là mức độ "gần gũi" của người dùng với người tạo ra edge. Nếu một người dùng thường xuyên thích, bình luận hoặc nhắn tin cho người tạo edge, giá trị affinity sẽ cao hơn, dẫn đến thứ hạng cao hơn cho bài đăng.

`Weight`: là giá trị được gán theo từng edge. Một bình luận có thể có trọng số cao hơn lượt thích, và do đó một bài đăng có nhiều bình luận hơn có khả năng đạt thứ hạng cao hơn.

`Decay`: là thước đo thời điểm tạo ra edge. Edge càng cũ, giá trị decay càng thấp và cuối cùng là thứ hạng cũng thấp hơn.

Ngày nay, các thuật toán phức tạp hơn nhiều, và việc xếp hạng được thực hiện bằng các mô hình machine learning có thể xem xét hàng nghìn yếu tố.

### Retweet

Retweet là một trong những yêu cầu mở rộng của chúng ta. Để triển khai tính năng này, chúng ta có thể đơn giản tạo một tweet mới với user id của người đang retweet tweet gốc, sau đó chỉnh sửa thuộc tính enum `type` và thuộc tính `content` của tweet mới để liên kết nó với tweet gốc.

Ví dụ, thuộc tính enum `type` có thể có giá trị tweet, tương tự như text, video, v.v., và `content` có thể là id của tweet gốc. Ở đây, dòng đầu tiên biểu diễn tweet gốc, còn dòng thứ hai là cách chúng ta biểu diễn một retweet.

| id                  | userID              | type  | content                      | createdAt     |
| ------------------- | ------------------- | ----- | ---------------------------- | ------------- |
| ad34-291a-45f6-b36c | 7a2c-62c4-4dc8-b1bb | text  | Hey, this is my first tweet… | 1658905644054 |
| f064-49ad-9aa2-84a6 | 6aa2-2bc9-4331-879f | tweet | ad34-291a-45f6-b36c          | 1658906165427 |

Đây là một cách triển khai rất cơ bản. Để cải thiện, chúng ta có thể tạo một table riêng để lưu các retweet.

### Search

Đôi khi các DBMS truyền thống không đủ hiệu năng, chúng ta cần một thứ cho phép lưu trữ, tìm kiếm và phân tích khối lượng dữ liệu khổng lồ một cách nhanh chóng và gần thời gian thực, trả về kết quả trong vài mili giây. [Elasticsearch](https://www.elastic.co) có thể giúp chúng ta với trường hợp sử dụng này.

[Elasticsearch](https://www.elastic.co) là một search và analytics engine phân tán, miễn phí và mã nguồn mở cho mọi loại dữ liệu, bao gồm văn bản, số, dữ liệu không gian địa lý, có cấu trúc và phi cấu trúc. Nó được xây dựng trên nền [Apache Lucene](https://lucene.apache.org).

**Làm thế nào để xác định các chủ đề đang thịnh hành (trending)?**

Chức năng trending sẽ được xây dựng dựa trên chức năng tìm kiếm. Chúng ta có thể cache các truy vấn, hashtag và chủ đề được tìm kiếm nhiều nhất trong `N` giây gần nhất và cập nhật chúng mỗi `M` giây bằng một cơ chế batch job nào đó. Thuật toán xếp hạng của chúng ta cũng có thể được áp dụng cho các chủ đề thịnh hành để tăng trọng số và cá nhân hóa chúng cho người dùng.

### Notifications

Push notification là một phần không thể thiếu của bất kỳ nền tảng mạng xã hội nào. Chúng ta có thể dùng message queue hoặc message broker như [Apache Kafka](https://kafka.apache.org) cùng với notification service để gửi yêu cầu đến [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) hoặc [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications), các dịch vụ này sẽ xử lý việc phân phối push notification đến thiết bị của người dùng.

_Để biết thêm chi tiết, tham khảo thiết kế hệ thống [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications), nơi chúng ta thảo luận chi tiết về push notification._

## Detailed design

Đã đến lúc thảo luận chi tiết các quyết định thiết kế của chúng ta.

### Data Partitioning

Để mở rộng các database theo chiều ngang, chúng ta cần phân vùng dữ liệu. Horizontal partitioning (hay [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) có thể là một bước đầu tốt. Chúng ta có thể dùng các sơ đồ phân vùng như:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

Các cách tiếp cận trên vẫn có thể gây phân phối dữ liệu và tải không đều, chúng ta có thể giải quyết bằng [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_Để biết thêm chi tiết, xem [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) và [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Mutual friends

Đối với bạn chung (mutual friends), chúng ta có thể xây dựng một social graph cho mọi người dùng. Mỗi node trong đồ thị biểu diễn một người dùng và một edge có hướng biểu diễn người theo dõi và người được theo dõi. Sau đó, chúng ta có thể duyệt qua những người theo dõi của một người dùng để tìm và gợi ý bạn chung. Điều này sẽ cần một graph database như [Neo4j](https://neo4j.com) hoặc [ArangoDB](https://www.arangodb.com).

Đây là một thuật toán khá đơn giản. Để cải thiện độ chính xác của gợi ý, chúng ta sẽ cần đưa một mô hình recommendation sử dụng machine learning vào thuật toán.

### Metrics và Analytics

Ghi nhận analytics và metrics là một trong những yêu cầu mở rộng của chúng ta. Vì chúng ta sẽ dùng [Apache Kafka](https://kafka.apache.org) để xuất bản đủ loại sự kiện, chúng ta có thể xử lý các sự kiện này và chạy analytics trên dữ liệu bằng [Apache Spark](https://spark.apache.org), một analytics engine hợp nhất mã nguồn mở để xử lý dữ liệu quy mô lớn.

### Caching

Trong ứng dụng mạng xã hội, chúng ta phải cẩn thận khi dùng cache vì người dùng mong đợi dữ liệu mới nhất. Vì vậy, để tránh các đợt tăng đột biến lưu lượng làm quá tải tài nguyên, chúng ta có thể cache 20% tweet hàng đầu.

Để cải thiện hiệu quả hơn nữa, chúng ta có thể thêm phân trang vào các API của hệ thống. Quyết định này sẽ hữu ích cho người dùng có băng thông mạng hạn chế, vì họ sẽ không phải tải các tin nhắn cũ trừ khi được yêu cầu.

**Nên dùng chính sách loại bỏ cache nào?**

Chúng ta có thể dùng các giải pháp như [Redis](https://redis.io) hoặc [Memcached](https://memcached.org) và cache 20% lưu lượng hằng ngày, nhưng chính sách loại bỏ cache nào sẽ phù hợp nhất với nhu cầu của chúng ta?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) có thể là một chính sách tốt cho hệ thống này. Theo chính sách này, key ít được sử dụng gần đây nhất sẽ bị loại bỏ trước.

**Xử lý cache miss như thế nào?**

Bất cứ khi nào có cache miss, server có thể truy cập trực tiếp database và cập nhật cache với các mục mới.

_Để biết thêm chi tiết, xem [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Truy cập và lưu trữ media

Như chúng ta biết, phần lớn dung lượng lưu trữ sẽ được dùng để lưu các tệp media như hình ảnh, video hoặc tệp khác. Media service của chúng ta sẽ xử lý cả việc truy cập lẫn lưu trữ các tệp media của người dùng.

Nhưng chúng ta có thể lưu tệp ở quy mô lớn ở đâu? Chúng ta đang tìm kiếm [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage). Object store chia các tệp dữ liệu thành những phần gọi là object. Sau đó, nó lưu các object này trong một kho lưu trữ duy nhất, kho này có thể trải rộng trên nhiều hệ thống được kết nối mạng. Chúng ta cũng có thể dùng hệ thống lưu trữ tệp phân tán như [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) hoặc [GlusterFS](https://www.gluster.org).

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) tăng tính sẵn sàng và dự phòng của nội dung trong khi giảm chi phí băng thông. Nói chung, các tệp tĩnh như hình ảnh và video được phục vụ từ CDN. Chúng ta có thể dùng các dịch vụ như [Amazon CloudFront](https://aws.amazon.com/cloudfront) hoặc [Cloudflare CDN](https://www.cloudflare.com/cdn) cho trường hợp này.

## Xác định và giải quyết các điểm nghẽn

![twitter-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-advanced-design.png)

Hãy xác định và giải quyết các điểm nghẽn như điểm lỗi đơn lẻ trong thiết kế:

- "Điều gì xảy ra nếu một trong các service bị crash?"
- "Chúng ta sẽ phân phối lưu lượng giữa các thành phần như thế nào?"
- "Làm thế nào để giảm tải cho database?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"
- "Làm thế nào để hệ thống thông báo của chúng ta vững chắc hơn?"
- "Làm thế nào để giảm chi phí lưu trữ media?"

Để làm cho hệ thống kiên cường hơn, chúng ta có thể làm những việc sau:

- Chạy nhiều instance của mỗi service.
- Đưa [load balancer](https://karanpratapsingh.com/courses/system-design/load-balancing) vào giữa client, server, database và cache server.
- Dùng nhiều read replica cho database.
- Nhiều instance và replica cho distributed cache.
- Việc gửi đúng một lần (exactly once delivery) và thứ tự thông điệp là thách thức trong hệ thống phân tán, chúng ta có thể dùng một [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) chuyên dụng như [Apache Kafka](https://kafka.apache.org) hoặc [NATS](https://nats.io) để làm hệ thống thông báo vững chắc hơn.
- Chúng ta có thể bổ sung khả năng xử lý và nén media vào media service để nén các tệp lớn, giúp tiết kiệm đáng kể dung lượng lưu trữ và giảm chi phí.

# Netflix

Hãy thiết kế một dịch vụ streaming video giống [Netflix](https://netflix.com), tương tự các dịch vụ như [Amazon Prime Video](https://www.primevideo.com), [Disney Plus](https://www.disneyplus.com), [Hulu](https://www.hulu.com), [Youtube](https://youtube.com), [Vimeo](https://vimeo.com), v.v.

## Netflix là gì?

Netflix là dịch vụ streaming đăng ký thuê bao, cho phép các thành viên xem chương trình truyền hình và phim trên các thiết bị kết nối internet. Dịch vụ có sẵn trên các nền tảng như Web, iOS, Android, TV, v.v.

## Yêu cầu

Hệ thống của chúng ta nên đáp ứng các yêu cầu sau:

### Yêu cầu chức năng (Functional requirements)

- Người dùng có thể stream và chia sẻ video.
- Đội ngũ nội dung (hoặc người dùng trong trường hợp YouTube) có thể tải lên video mới (phim, tập phim truyền hình và các nội dung khác).
- Người dùng có thể tìm kiếm video bằng tiêu đề hoặc tag.
- Người dùng có thể bình luận về một video tương tự YouTube.

### Yêu cầu phi chức năng (Non-functional requirements)

- Tính sẵn sàng cao với độ trễ tối thiểu.
- Độ tin cậy cao, không được mất bất kỳ lượt tải lên nào.
- Hệ thống phải có khả năng mở rộng và hiệu quả.

### Yêu cầu mở rộng (Extended requirements)

- Một số nội dung nhất định nên bị [chặn theo địa lý (geo-blocked)](https://en.wikipedia.org/wiki/Geo-blocking).
- Tiếp tục phát video từ điểm người dùng đã dừng lại.
- Ghi nhận metrics và analytics của video.

## Ước lượng và ràng buộc

Hãy bắt đầu với phần ước lượng và ràng buộc.

_Lưu ý: Hãy chắc chắn kiểm tra lại mọi giả định về quy mô hoặc lưu lượng với người phỏng vấn._

### Lưu lượng

Đây sẽ là một hệ thống thiên về đọc. Giả sử chúng ta có 1 tỷ người dùng tổng cộng với 200 triệu người dùng hoạt động hằng ngày (DAU), và trung bình mỗi người dùng xem 5 video mỗi ngày. Điều này cho chúng ta 1 tỷ lượt xem video mỗi ngày.

$$
200 \space million \times 5 \space videos = 1 \space billion/day
$$

Giả sử tỷ lệ đọc/ghi là `200:1`, khoảng 5 triệu video sẽ được tải lên mỗi ngày.

$$
\frac{1}{200} \times 1 \space billion = 5 \space million/day
$$

**Requests Per Second (RPS) của hệ thống sẽ là bao nhiêu?**

1 tỷ request mỗi ngày tương đương với 12K request mỗi giây.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Lưu trữ

Nếu giả sử mỗi video có kích thước trung bình 100 MB, chúng ta sẽ cần khoảng 500 TB lưu trữ mỗi ngày.

$$
5 \space million \times 100 \space MB = 500 \space TB/day
$$

Và trong 10 năm, chúng ta sẽ cần đến 1.825 PB lưu trữ.

$$
500 \space TB \times 365 \space days \times 10 \space years = \sim 1,825 \space PB
$$

### Băng thông

Vì hệ thống xử lý 500 TB lưu lượng đi vào mỗi ngày, chúng ta sẽ cần băng thông tối thiểu khoảng 5.8 GB mỗi giây.

$$
\frac{500 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5.8 \space GB/second
$$

### Ước lượng mức cao

Dưới đây là ước lượng mức cao của chúng ta:

| Loại                      | Ước lượng    |
| ------------------------- | ------------ |
| Người dùng hoạt động hằng ngày (DAU) | 200 triệu |
| Requests per second (RPS) | 12K/s        |
| Lưu trữ (mỗi ngày)        | ~500 TB      |
| Lưu trữ (10 năm)          | ~1,825 PB    |
| Băng thông                | ~5.8 GB/s    |

## Data model design

Đây là data model tổng quát phản ánh các yêu cầu của chúng ta.

![netflix-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-datamodel.png)

Chúng ta có các table sau:

**users**

Table này chứa thông tin của người dùng như `name`, `email`, `dob`, và các chi tiết khác.

**videos**

Đúng như tên gọi, table này lưu video và các thuộc tính của chúng như `title`, `streamURL`, `tags`, v.v. Chúng ta cũng lưu `userID` tương ứng.

**tags**

Table này chỉ đơn giản lưu các tag gắn với một video.

**views**

Table này giúp chúng ta lưu tất cả lượt xem nhận được trên một video.

**comments**

Table này lưu tất cả bình luận nhận được trên một video (giống YouTube).

### Nên dùng loại database nào?

Mặc dù data model có vẻ khá quan hệ, chúng ta không nhất thiết phải lưu mọi thứ trong một database duy nhất, vì điều này có thể hạn chế khả năng mở rộng và nhanh chóng trở thành điểm nghẽn.

Chúng ta sẽ chia dữ liệu giữa các service khác nhau, mỗi service sở hữu một table cụ thể. Sau đó, chúng ta có thể dùng một relational database như [PostgreSQL](https://www.postgresql.org) hoặc một NoSQL database phân tán như [Apache Cassandra](https://cassandra.apache.org/_/index.html) cho trường hợp sử dụng này.

## API design

Hãy thực hiện một thiết kế API cơ bản cho các service của chúng ta:

### Tải lên video

Với một byte stream, API này cho phép video được tải lên service của chúng ta.

```tsx
uploadVideo(title: string, description: string, data: Stream<byte>, tags?: string[]): boolean
```

**Parameters**

Title (`string`): Tiêu đề của video mới.

Description (`string`): Mô tả của video mới.

Data (`byte[]`): Byte stream của dữ liệu video.

Tags (`string[]`): Các tag của video _(tùy chọn)_.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Stream video

API này cho phép người dùng stream video với codec và độ phân giải mong muốn.

```tsx
streamVideo(videoID: UUID, codec: Enum<string>, resolution: Tuple<int>, offset?: int): VideoStream
```

**Parameters**

Video ID (`UUID`): ID của video cần được stream.

Codec (`Enum<string>`): [Codec](https://en.wikipedia.org/wiki/Video_codec) yêu cầu của video, chẳng hạn như `h.265`, `h.264`, `VP9`, v.v.

Resolution (`Tuple<int>`): [Độ phân giải](https://en.wikipedia.org/wiki/Display_resolution) của video được yêu cầu.

Offset (`int`): Vị trí bắt đầu của luồng video tính bằng giây, để stream dữ liệu từ bất kỳ điểm nào trong video _(tùy chọn)_.

**Returns**

Stream (`VideoStream`): Luồng dữ liệu của video được yêu cầu.

### Tìm kiếm video

API này cho phép người dùng tìm kiếm video dựa trên tiêu đề hoặc tag.

```tsx
searchVideo(query: string, nextPage?: string): Video[]
```

**Parameters**

Query (`string`): Truy vấn tìm kiếm từ người dùng.

Next Page (`string`): Token cho trang tiếp theo, có thể dùng để phân trang _(tùy chọn)_.

**Returns**

Videos (`Video[]`): Tất cả video có sẵn cho một truy vấn tìm kiếm cụ thể.

### Thêm bình luận

API này cho phép người dùng đăng bình luận về một video (giống YouTube).

```tsx
comment(videoID: UUID, comment: string): boolean
```

**Parameters**

VideoID (`UUID`): ID của video người dùng muốn bình luận.

Comment (`string`): Nội dung văn bản của bình luận.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

## High-level design

Bây giờ hãy thực hiện thiết kế mức cao cho hệ thống.

### Architecture

Chúng ta sẽ dùng [kiến trúc microservices](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) vì nó giúp mở rộng theo chiều ngang và tách rời các service dễ dàng hơn. Mỗi service sẽ sở hữu data model riêng của nó. Hãy thử chia hệ thống thành một số service cốt lõi.

**User Service**

Service này xử lý các vấn đề liên quan đến người dùng như xác thực và thông tin người dùng.

**Stream Service**

Stream service sẽ xử lý các chức năng liên quan đến stream video.

**Search Service**

Service này chịu trách nhiệm xử lý chức năng tìm kiếm. Nó sẽ được thảo luận chi tiết riêng.

**Media service**

Service này sẽ xử lý việc tải lên và xử lý video. Nó sẽ được thảo luận chi tiết riêng.

**Analytics Service**

Service này sẽ được dùng cho các use case liên quan đến metrics và analytics.

**Còn giao tiếp giữa các service và service discovery thì sao?**

Vì kiến trúc của chúng ta dựa trên microservices, các service cũng sẽ giao tiếp với nhau. Nói chung, REST hoặc HTTP hoạt động tốt, nhưng chúng ta có thể cải thiện hiệu năng hơn nữa bằng [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc), vốn nhẹ và hiệu quả hơn.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) là một việc khác mà chúng ta phải tính đến. Chúng ta cũng có thể dùng service mesh cho phép giao tiếp giữa các service riêng lẻ được quản lý, có thể quan sát và an toàn.

_Lưu ý: Tìm hiểu thêm về [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) và cách chúng so sánh với nhau._

### Xử lý video (Video processing)

![video-processing-pipeline](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/video-processing-pipeline.png)

Có rất nhiều biến số khi xử lý video. Ví dụ, dữ liệu thô 8K dài hai giờ từ một camera cao cấp có thể lên đến 4 TB, vì vậy chúng ta cần một quy trình xử lý nào đó để giảm chi phí lưu trữ và phân phối.

Dưới đây là cách chúng ta có thể xử lý video sau khi đội ngũ nội dung (hoặc người dùng trong trường hợp YouTube) tải lên và được xếp hàng chờ xử lý trong [message queue](https://karanpratapsingh.com/courses/system-design/message-queues) của chúng ta.

Hãy thảo luận cách hoạt động:

- **File Chunker**

![file-chunking](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/file-chunking.png)

Đây là bước đầu tiên của pipeline xử lý. File chunking là quá trình chia một tệp thành các phần nhỏ hơn gọi là chunk. Nó có thể giúp loại bỏ các bản sao trùng lặp của dữ liệu lặp lại trên storage, và giảm lượng dữ liệu gửi qua mạng bằng cách chỉ chọn các chunk đã thay đổi.

Thông thường, một tệp video có thể được chia thành các chunk có kích thước bằng nhau dựa trên timestamp, nhưng Netflix lại chia chunk dựa trên cảnh (scene). Sự khác biệt nhỏ này tạo ra khác biệt lớn cho trải nghiệm người dùng, vì mỗi khi client yêu cầu một chunk từ server, khả năng bị gián đoạn sẽ thấp hơn do toàn bộ một cảnh được tải về.

- **Content Filter**

Bước này kiểm tra xem video có tuân thủ chính sách nội dung của nền tảng hay không. Điều này có thể được duyệt trước như trường hợp của Netflix theo [xếp hạng nội dung](https://en.wikipedia.org/wiki/Motion_picture_content_rating_system) của media, hoặc có thể được thực thi nghiêm ngặt như YouTube.

Toàn bộ quy trình này được thực hiện bởi một mô hình machine learning, thực hiện kiểm tra bản quyền, vi phạm bản quyền và nội dung NSFW. Nếu phát hiện vấn đề, chúng ta có thể đẩy tác vụ vào [dead-letter queue (DLQ)](https://karanpratapsingh.com/courses/system-design/message-queues#dead-letter-queues) và một người trong đội kiểm duyệt có thể kiểm tra thêm.

- **Transcoder**

[Transcoding](https://en.wikipedia.org/wiki/Transcoding) là quá trình dữ liệu gốc được giải mã sang một định dạng trung gian không nén, sau đó được mã hóa sang định dạng đích. Quá trình này sử dụng các [codec](https://en.wikipedia.org/wiki/Video_codec) khác nhau để điều chỉnh bitrate, downsample hình ảnh hoặc mã hóa lại media.

Kết quả là một tệp có dung lượng nhỏ hơn và định dạng tối ưu hơn nhiều cho các thiết bị đích. Các giải pháp độc lập như [FFmpeg](https://ffmpeg.org) hoặc giải pháp trên cloud như [AWS Elemental MediaConvert](https://aws.amazon.com/mediaconvert) có thể được dùng để triển khai bước này của pipeline.

- **Quality Conversion**

Đây là bước cuối cùng của pipeline xử lý, và đúng như tên gọi, bước này xử lý việc chuyển đổi media đã transcode từ bước trước sang các độ phân giải khác nhau như 4K, 1440p, 1080p, 720p, v.v.

Nó cho phép chúng ta lấy chất lượng video mong muốn theo yêu cầu của người dùng, và khi tệp media xử lý xong, nó sẽ được tải lên một distributed file storage như [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs), [GlusterFS](https://www.gluster.org), hoặc một [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) như [Amazon S3](https://aws.amazon.com/s3) để truy xuất sau này khi stream.

_Lưu ý: Chúng ta có thể bổ sung thêm các bước khác như tạo phụ đề và thumbnail vào pipeline._

**Tại sao chúng ta dùng message queue?**

Xử lý video như một tác vụ chạy lâu và dùng [message queue](https://karanpratapsingh.com/courses/system-design/message-queues) là hợp lý hơn nhiều. Điều này cũng tách pipeline xử lý video khỏi chức năng tải lên. Chúng ta có thể dùng các công cụ như [Amazon SQS](https://aws.amazon.com/sqs) hoặc [RabbitMQ](https://www.rabbitmq.com) để hỗ trợ việc này.

### Stream video

Stream video là một tác vụ đầy thách thức cả từ phía client lẫn server. Hơn nữa, tốc độ kết nối internet khác nhau rất nhiều giữa các người dùng. Để đảm bảo người dùng không phải tải lại cùng một nội dung, chúng ta có thể dùng [Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network).

Netflix đi xa hơn với chương trình [Open Connect](https://openconnect.netflix.com) của họ. Trong cách tiếp cận này, họ hợp tác với hàng nghìn Internet Service Provider (ISP) để bản địa hóa lưu lượng và phân phối nội dung hiệu quả hơn.

**Sự khác biệt giữa Open Connect của Netflix và Content Delivery Network (CDN) truyền thống là gì?**

Netflix Open Connect là một [Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) được xây dựng riêng, chịu trách nhiệm phục vụ lưu lượng video của Netflix. Khoảng 95% lưu lượng trên toàn cầu được phân phối qua các kết nối trực tiếp giữa Open Connect và các ISP mà khách hàng của họ dùng để truy cập internet.

Hiện tại, họ có các Open Connect Appliance (OCA) ở hơn 1000 địa điểm riêng biệt trên khắp thế giới. Trong trường hợp có sự cố, các Open Connect Appliance (OCA) có thể failover, và lưu lượng có thể được chuyển hướng đến server của Netflix.

Ngoài ra, chúng ta có thể dùng các giao thức [Adaptive bitrate streaming](https://en.wikipedia.org/wiki/Adaptive_bitrate_streaming) như [HTTP Live Streaming (HLS)](https://en.wikipedia.org/wiki/HTTP_Live_Streaming), được thiết kế để đảm bảo độ tin cậy, và nó tự động thích ứng với điều kiện mạng bằng cách tối ưu việc phát theo tốc độ kết nối khả dụng.

Cuối cùng, để phát video từ điểm người dùng đã dừng lại (một phần trong yêu cầu mở rộng), chúng ta chỉ cần dùng thuộc tính `offset` đã lưu trong table `views` để lấy chunk cảnh tại timestamp đó và tiếp tục phát cho người dùng.

### Tìm kiếm (Searching)

Đôi khi các DBMS truyền thống không đủ hiệu năng, chúng ta cần một thứ cho phép lưu trữ, tìm kiếm và phân tích khối lượng dữ liệu khổng lồ một cách nhanh chóng và gần thời gian thực, trả về kết quả trong vài mili giây. [Elasticsearch](https://www.elastic.co) có thể giúp chúng ta với trường hợp sử dụng này.

[Elasticsearch](https://www.elastic.co) là một search và analytics engine phân tán, miễn phí và mã nguồn mở cho mọi loại dữ liệu, bao gồm văn bản, số, dữ liệu không gian địa lý, có cấu trúc và phi cấu trúc. Nó được xây dựng trên nền [Apache Lucene](https://lucene.apache.org).

**Làm thế nào để xác định nội dung thịnh hành (trending)?**

Chức năng trending sẽ được xây dựng dựa trên chức năng tìm kiếm. Chúng ta có thể cache các truy vấn được tìm kiếm nhiều nhất trong `N` giây gần nhất và cập nhật chúng mỗi `M` giây bằng một cơ chế batch job nào đó.

### Chia sẻ (Sharing)

Chia sẻ nội dung là một phần quan trọng của bất kỳ nền tảng nào. Để làm việc này, chúng ta có thể có một service URL shortener để tạo URL ngắn cho người dùng chia sẻ.

_Để biết thêm chi tiết, tham khảo thiết kế hệ thống [URL Shortener](https://karanpratapsingh.com/courses/system-design/url-shortener)._

## Detailed design

Đã đến lúc thảo luận chi tiết các quyết định thiết kế của chúng ta.

### Data Partitioning

Để mở rộng các database theo chiều ngang, chúng ta cần phân vùng dữ liệu. Horizontal partitioning (hay [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) có thể là một bước đầu tốt. Chúng ta có thể dùng các sơ đồ phân vùng như:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

Các cách tiếp cận trên vẫn có thể gây phân phối dữ liệu và tải không đều, chúng ta có thể giải quyết bằng [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_Để biết thêm chi tiết, xem [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) và [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Geo-blocking

Các nền tảng như Netflix và YouTube sử dụng [Geo-blocking](https://en.wikipedia.org/wiki/Geo-blocking) để hạn chế nội dung ở một số khu vực địa lý hoặc quốc gia nhất định. Việc này chủ yếu do các luật phân phối mà Netflix phải tuân thủ khi ký thỏa thuận với các công ty sản xuất và phân phối. Với YouTube, việc này sẽ do người dùng kiểm soát trong quá trình xuất bản nội dung.

Chúng ta có thể xác định vị trí người dùng dựa trên [IP](https://karanpratapsingh.com/courses/system-design/ip) của họ hoặc cài đặt vùng trong hồ sơ, sau đó dùng các dịch vụ như [Amazon CloudFront](https://aws.amazon.com/cloudfront), vốn hỗ trợ tính năng hạn chế địa lý, hoặc một [geolocation routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html) với [Amazon Route53](https://aws.amazon.com/route53) để hạn chế nội dung và chuyển hướng người dùng đến trang lỗi nếu nội dung không có sẵn ở khu vực hoặc quốc gia đó.

### Recommendations

Netflix sử dụng một mô hình machine learning dựa trên lịch sử xem của người dùng để dự đoán người dùng có thể muốn xem gì tiếp theo, và có thể dùng một thuật toán như [Collaborative Filtering](https://en.wikipedia.org/wiki/Collaborative_filtering).

Tuy nhiên, Netflix (cũng như YouTube) sử dụng thuật toán riêng gọi là Netflix Recommendation Engine, có thể theo dõi nhiều điểm dữ liệu như:

- Thông tin hồ sơ người dùng như tuổi, giới tính và vị trí.
- Hành vi duyệt và cuộn của người dùng.
- Thời gian và ngày người dùng xem một tựa phim.
- Thiết bị được dùng để stream nội dung.
- Số lần tìm kiếm và các từ khóa đã tìm.

_Để biết thêm chi tiết, tham khảo [nghiên cứu về recommendation của Netflix](https://research.netflix.com/research-area/recommendations)._

### Metrics và Analytics

Ghi nhận analytics và metrics là một trong những yêu cầu mở rộng của chúng ta. Chúng ta có thể thu thập dữ liệu từ các service khác nhau và chạy analytics trên dữ liệu đó bằng [Apache Spark](https://spark.apache.org), một analytics engine hợp nhất mã nguồn mở để xử lý dữ liệu quy mô lớn. Ngoài ra, chúng ta có thể lưu các metadata quan trọng trong table views để tăng thêm điểm dữ liệu cho hệ thống.

### Caching

Trong nền tảng streaming, caching rất quan trọng. Chúng ta phải có khả năng cache càng nhiều nội dung media tĩnh càng tốt để cải thiện trải nghiệm người dùng. Chúng ta có thể dùng các giải pháp như [Redis](https://redis.io) hoặc [Memcached](https://memcached.org), nhưng chính sách loại bỏ cache nào sẽ phù hợp nhất với nhu cầu của chúng ta?

**Nên dùng chính sách loại bỏ cache nào?**

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) có thể là một chính sách tốt cho hệ thống này. Theo chính sách này, key ít được sử dụng gần đây nhất sẽ bị loại bỏ trước.

**Xử lý cache miss như thế nào?**

Bất cứ khi nào có cache miss, server có thể truy cập trực tiếp database và cập nhật cache với các mục mới.

_Để biết thêm chi tiết, xem [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Truyền và lưu trữ media (Media streaming and storage)

Vì phần lớn dung lượng lưu trữ sẽ được dùng để lưu các tệp media như thumbnail và video. Theo thảo luận trước đó, media service sẽ xử lý cả việc tải lên lẫn xử lý các tệp media.

Chúng ta sẽ dùng distributed file storage như [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs), [GlusterFS](https://www.gluster.org), hoặc một [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) như [Amazon S3](https://aws.amazon.com/s3) để lưu trữ và stream nội dung.

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) tăng tính sẵn sàng và dự phòng của nội dung trong khi giảm chi phí băng thông. Nói chung, các tệp tĩnh như hình ảnh và video được phục vụ từ CDN. Chúng ta có thể dùng các dịch vụ như [Amazon CloudFront](https://aws.amazon.com/cloudfront) hoặc [Cloudflare CDN](https://www.cloudflare.com/cdn) cho trường hợp này.

## Xác định và giải quyết các điểm nghẽn

![netflix-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-advanced-design.png)

Hãy xác định và giải quyết các điểm nghẽn như điểm lỗi đơn lẻ trong thiết kế:

- "Điều gì xảy ra nếu một trong các service bị crash?"
- "Chúng ta sẽ phân phối lưu lượng giữa các thành phần như thế nào?"
- "Làm thế nào để giảm tải cho database?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"

Để làm cho hệ thống kiên cường hơn, chúng ta có thể làm những việc sau:

- Chạy nhiều instance của mỗi service.
- Đưa [load balancer](https://karanpratapsingh.com/courses/system-design/load-balancing) vào giữa client, server, database và cache server.
- Dùng nhiều read replica cho database.
- Nhiều instance và replica cho distributed cache.

# Uber

Hãy thiết kế một dịch vụ gọi xe giống [Uber](https://uber.com), tương tự các dịch vụ như [Lyft](https://www.lyft.com), [OLA Cabs](https://www.olacabs.com), v.v.

## Uber là gì?

Uber là nhà cung cấp dịch vụ di chuyển, cho phép người dùng đặt chuyến xe và tài xế đưa họ đi theo cách tương tự taxi. Nó có sẵn trên web và các nền tảng di động như Android và iOS.

## Yêu cầu

Hệ thống của chúng ta nên đáp ứng các yêu cầu sau:

### Yêu cầu chức năng (Functional requirements)

Chúng ta sẽ thiết kế hệ thống cho hai loại người dùng: Khách hàng (Customers) và Tài xế (Drivers).

**Khách hàng**

- Khách hàng có thể xem tất cả xe trong khu vực lân cận với thời gian đến dự kiến (ETA) và thông tin giá.
- Khách hàng có thể đặt xe đến một điểm đến.
- Khách hàng có thể xem vị trí của tài xế.

**Tài xế**

- Tài xế có thể chấp nhận hoặc từ chối chuyến xe do khách hàng yêu cầu.
- Sau khi tài xế chấp nhận chuyến xe, họ sẽ thấy vị trí đón của khách hàng.
- Tài xế có thể đánh dấu chuyến đi đã hoàn thành khi đến điểm đến.

### Yêu cầu phi chức năng (Non-functional requirements)

- Độ tin cậy cao.
- Tính sẵn sàng cao với độ trễ tối thiểu.
- Hệ thống phải có khả năng mở rộng và hiệu quả.

### Yêu cầu mở rộng (Extended requirements)

- Khách hàng có thể đánh giá chuyến đi sau khi hoàn thành.
- Xử lý thanh toán.
- Metrics và analytics.

## Ước lượng và ràng buộc

Hãy bắt đầu với phần ước lượng và ràng buộc.

_Lưu ý: Hãy chắc chắn kiểm tra lại mọi giả định về quy mô hoặc lưu lượng với người phỏng vấn._

### Lưu lượng

Giả sử chúng ta có 100 triệu người dùng hoạt động hằng ngày (DAU) với 1 triệu tài xế, và trung bình nền tảng của chúng ta cho phép 10 triệu chuyến xe mỗi ngày.

Nếu trung bình mỗi người dùng thực hiện 10 hành động (như kiểm tra xe còn trống, giá cước, đặt xe, v.v.), chúng ta sẽ phải xử lý 1 tỷ request mỗi ngày.

$$
100 \space million \times 10 \space actions = 1 \space billion/day
$$

**Requests Per Second (RPS) của hệ thống sẽ là bao nhiêu?**

1 tỷ request mỗi ngày tương đương với 12K request mỗi giây.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Lưu trữ

Nếu giả sử mỗi bản ghi trung bình có kích thước 400 byte, chúng ta sẽ cần khoảng 400 GB dung lượng database mỗi ngày.

$$
1 \space billion \times 400 \space bytes = \sim 400 \space GB/day
$$

Và trong 10 năm, chúng ta sẽ cần khoảng 1.4 PB lưu trữ.

$$
400 \space GB \times 10 \space years \times 365 \space days = \sim 1.4 \space PB
$$

### Băng thông

Vì hệ thống xử lý 400 GB lưu lượng đi vào mỗi ngày, chúng ta sẽ cần băng thông tối thiểu khoảng 5 MB mỗi giây.

$$
\frac{400 \space GB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5 \space MB/second
$$

### Ước lượng mức cao

Dưới đây là ước lượng mức cao của chúng ta:

| Loại                      | Ước lượng   |
| ------------------------- | ----------- |
| Người dùng hoạt động hằng ngày (DAU) | 100 triệu |
| Requests per second (RPS) | 12K/s       |
| Lưu trữ (mỗi ngày)        | ~400 GB     |
| Lưu trữ (10 năm)          | ~1.4 PB     |
| Băng thông                | ~5 MB/s     |

## Data model design

Đây là data model tổng quát phản ánh các yêu cầu của chúng ta.

![uber-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-datamodel.png)

Chúng ta có các table sau:

**customers**

Table này chứa thông tin của khách hàng như `name`, `email`, và các chi tiết khác.

**drivers**

Table này chứa thông tin của tài xế như `name`, `email`, `dob` và các chi tiết khác.

**trips**

Table này biểu diễn chuyến đi của khách hàng và lưu dữ liệu như `source`, `destination`, và `status` của chuyến đi.

**cabs**

Table này lưu dữ liệu như biển số đăng ký và loại xe (như Uber Go, Uber XL, v.v.) của chiếc xe mà tài xế sẽ lái.

**ratings**

Đúng như tên gọi, table này lưu `rating` và `feedback` cho chuyến đi.

**payments**

Table payments chứa dữ liệu liên quan đến thanh toán kèm theo `tripID` tương ứng.

### Nên dùng loại database nào?

Mặc dù data model có vẻ khá quan hệ, chúng ta không nhất thiết phải lưu mọi thứ trong một database duy nhất, vì điều này có thể hạn chế khả năng mở rộng và nhanh chóng trở thành điểm nghẽn.

Chúng ta sẽ chia dữ liệu giữa các service khác nhau, mỗi service sở hữu một table cụ thể. Sau đó, chúng ta có thể dùng một relational database như [PostgreSQL](https://www.postgresql.org) hoặc một NoSQL database phân tán như [Apache Cassandra](https://cassandra.apache.org/_/index.html) cho trường hợp sử dụng này.

## API design

Hãy thực hiện một thiết kế API cơ bản cho các service của chúng ta:

### Yêu cầu chuyến xe (Request a Ride)

Thông qua API này, khách hàng có thể yêu cầu một chuyến xe.

```tsx
requestRide(customerID: UUID, source: Tuple<float>, destination: Tuple<float>, cabType: Enum<string>, paymentMethod: Enum<string>): Ride
```

**Parameters**

Customer ID (`UUID`): ID của khách hàng.

Source (`Tuple<float>`): Tuple chứa vĩ độ và kinh độ của điểm xuất phát của chuyến đi.

Destination (`Tuple<float>`): Tuple chứa vĩ độ và kinh độ của điểm đến của chuyến đi.

**Returns**

Result (`Ride`): Thông tin chuyến xe liên quan của chuyến đi.

### Hủy chuyến xe (Cancel the Ride)

API này cho phép khách hàng hủy chuyến xe.

```tsx
cancelRide(customerID: UUID, reason?: string): boolean
```

**Parameters**

Customer ID (`UUID`): ID của khách hàng.

Reason (`string`): Lý do hủy chuyến xe _(tùy chọn)_.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Chấp nhận hoặc từ chối chuyến xe (Accept or Deny the Ride)

API này cho phép tài xế chấp nhận hoặc từ chối chuyến đi.

```tsx
acceptRide(driverID: UUID, rideID: UUID): boolean
denyRide(driverID: UUID, rideID: UUID): boolean
```

**Parameters**

Driver ID (`UUID`): ID của tài xế.

Ride ID (`UUID`): ID của chuyến xe do khách hàng yêu cầu.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Bắt đầu hoặc kết thúc chuyến đi (Start or End the Trip)

Thông qua API này, tài xế có thể bắt đầu và kết thúc chuyến đi.

```tsx
startTrip(driverID: UUID, tripID: UUID): boolean
endTrip(driverID: UUID, tripID: UUID): boolean
```

**Parameters**

Driver ID (`UUID`): ID của tài xế.

Trip ID (`UUID`): ID của chuyến đi được yêu cầu.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

### Đánh giá chuyến đi (Rate the Trip)

API này cho phép khách hàng đánh giá chuyến đi.

```tsx
rateTrip(customerID: UUID, tripID: UUID, rating: int, feedback?: string): boolean
```

**Parameters**

Customer ID (`UUID`): ID của khách hàng.

Trip ID (`UUID`): ID của chuyến đi đã hoàn thành.

Rating (`int`): Điểm đánh giá của chuyến đi.

Feedback (`string`): Phản hồi của khách hàng về chuyến đi _(tùy chọn)_.

**Returns**

Result (`boolean`): Cho biết thao tác có thành công hay không.

## High-level design

Bây giờ hãy thực hiện thiết kế mức cao cho hệ thống.

### Architecture

Chúng ta sẽ dùng [kiến trúc microservices](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) vì nó giúp mở rộng theo chiều ngang và tách rời các service dễ dàng hơn. Mỗi service sẽ sở hữu data model riêng của nó. Hãy thử chia hệ thống thành một số service cốt lõi.

**Customer Service**

Service này xử lý các vấn đề liên quan đến khách hàng như xác thực và thông tin khách hàng.

**Driver Service**

Service này xử lý các vấn đề liên quan đến tài xế như xác thực và thông tin tài xế.

**Ride Service**

Service này chịu trách nhiệm ghép chuyến (ride matching) và tổng hợp quadtree. Nó sẽ được thảo luận chi tiết riêng.

**Trip Service**

Service này xử lý các chức năng liên quan đến chuyến đi trong hệ thống.

**Payment Service**

Service này chịu trách nhiệm xử lý thanh toán trong hệ thống.

**Notification Service**

Service này chỉ đơn giản gửi push notification đến người dùng. Nó sẽ được thảo luận chi tiết riêng.

**Analytics Service**

Service này sẽ được dùng cho các use case liên quan đến metrics và analytics.

**Còn giao tiếp giữa các service và service discovery thì sao?**

Vì kiến trúc của chúng ta dựa trên microservices, các service cũng sẽ giao tiếp với nhau. Nói chung, REST hoặc HTTP hoạt động tốt, nhưng chúng ta có thể cải thiện hiệu năng hơn nữa bằng [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc), vốn nhẹ và hiệu quả hơn.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) là một việc khác mà chúng ta phải tính đến. Chúng ta cũng có thể dùng service mesh cho phép giao tiếp giữa các service riêng lẻ được quản lý, có thể quan sát và an toàn.

_Lưu ý: Tìm hiểu thêm về [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) và cách chúng so sánh với nhau._

### Service hoạt động như thế nào?

Dưới đây là cách service của chúng ta được kỳ vọng sẽ hoạt động:

![uber-working](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-working.png)

1. Khách hàng yêu cầu một chuyến xe bằng cách chỉ định điểm xuất phát, điểm đến, loại xe, phương thức thanh toán, v.v.
2. Ride service ghi nhận yêu cầu này, tìm các tài xế gần đó và tính toán thời gian đến dự kiến (ETA).
3. Yêu cầu sau đó được phát đến các tài xế gần đó để họ chấp nhận hoặc từ chối.
4. Nếu tài xế chấp nhận, khách hàng được thông báo về vị trí trực tiếp của tài xế cùng thời gian đến dự kiến (ETA) trong khi chờ đón.
5. Khách hàng được đón và tài xế có thể bắt đầu chuyến đi.
6. Khi đến điểm đến, tài xế sẽ đánh dấu chuyến xe đã hoàn thành và thu tiền.
7. Sau khi thanh toán hoàn tất, khách hàng có thể để lại đánh giá và phản hồi cho chuyến đi nếu muốn.

### Theo dõi vị trí (Location Tracking)

Làm thế nào để gửi và nhận dữ liệu vị trí trực tiếp từ client (khách hàng và tài xế) đến backend một cách hiệu quả? Chúng ta có hai lựa chọn khác nhau:

**Pull model**

Client có thể định kỳ gửi yêu cầu HTTP đến server để báo cáo vị trí hiện tại và nhận thông tin ETA và giá cước. Điều này có thể đạt được bằng các kỹ thuật như [Long polling](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling).

**Push model**

Client mở một kết nối sống lâu với server, và khi có dữ liệu mới, dữ liệu sẽ được đẩy đến client. Chúng ta có thể dùng [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) hoặc [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) cho việc này.

Cách tiếp cận pull model không có khả năng mở rộng vì nó tạo ra overhead request không cần thiết lên server, và phần lớn thời gian phản hồi sẽ rỗng, gây lãng phí tài nguyên. Để giảm thiểu độ trễ, dùng push model với [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) là lựa chọn tốt hơn, vì khi kết nối với client đang mở, chúng ta có thể đẩy dữ liệu đến client ngay khi nó sẵn sàng mà không có độ trễ. Ngoài ra, WebSockets hỗ trợ giao tiếp full-duplex, khác với [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) vốn chỉ một chiều.

Ngoài ra, ứng dụng client nên có một cơ chế background job nào đó để ping vị trí GPS khi ứng dụng chạy nền.

_Lưu ý: Tìm hiểu thêm về [Long polling, WebSockets, Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)._

### Ghép chuyến xe (Ride Matching)

Chúng ta cần một cách để lưu trữ và truy vấn các tài xế gần đó một cách hiệu quả. Hãy khám phá các giải pháp khác nhau mà chúng ta có thể đưa vào thiết kế.

**SQL**

Chúng ta đã có vĩ độ và kinh độ của khách hàng, và với các database như [PostgreSQL](https://www.postgresql.org) và [MySQL](https://www.mysql.com), chúng ta có thể thực hiện truy vấn để tìm vị trí tài xế gần đó dựa trên vĩ độ và kinh độ (X, Y) trong bán kính (R).

```sql
SELECT * FROM locations WHERE lat BETWEEN X-R AND X+R AND long BETWEEN Y-R AND Y+R
```

Tuy nhiên, cách này không có khả năng mở rộng, và việc thực hiện truy vấn này trên tập dữ liệu lớn sẽ rất chậm.

**Geohashing**

[Geohashing](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#geohashing) là một phương pháp [geocoding](https://en.wikipedia.org/wiki/Address_geocoding) dùng để mã hóa tọa độ địa lý như vĩ độ và kinh độ thành các chuỗi chữ-số ngắn. Nó được [Gustavo Niemeyer](https://twitter.com/gniemeyer) tạo ra vào năm 2008.

Geohash là một spatial index phân cấp sử dụng bảng mã Base-32, ký tự đầu tiên trong geohash xác định vị trí ban đầu là một trong 32 ô. Ô này cũng chứa 32 ô con. Điều này có nghĩa là để biểu diễn một điểm, thế giới được chia đệ quy thành các ô nhỏ hơn và nhỏ hơn sau mỗi bit bổ sung, cho đến khi đạt được độ chính xác mong muốn. Hệ số độ chính xác cũng quyết định kích thước của ô.

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

Ví dụ, San Francisco với tọa độ `37.7564, -122.4016` có thể được biểu diễn dưới dạng geohash là `9q8yy9mf`.

Bây giờ, dùng geohash của khách hàng, chúng ta có thể xác định tài xế khả dụng gần nhất bằng cách so sánh đơn giản với geohash của tài xế. Để có hiệu năng tốt hơn, chúng ta sẽ index và lưu geohash của tài xế trong bộ nhớ để truy xuất nhanh hơn.

**Quadtrees**

[Quadtree](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees) là một cấu trúc dữ liệu dạng cây trong đó mỗi node nội bộ có đúng bốn node con. Chúng thường được dùng để phân vùng không gian hai chiều bằng cách chia đệ quy nó thành bốn góc phần tư hoặc vùng. Mỗi node con hoặc node lá lưu thông tin không gian. Quadtree là phiên bản hai chiều của [Octree](https://en.wikipedia.org/wiki/Octree), dùng để phân vùng không gian ba chiều.

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

Quadtree cho phép chúng ta tìm các điểm trong một phạm vi hai chiều một cách hiệu quả, trong đó các điểm được định nghĩa là tọa độ vĩ độ/kinh độ hoặc tọa độ Descartes (x, y).

Chúng ta có thể tiết kiệm thêm tính toán bằng cách chỉ chia nhỏ một node sau khi đạt đến một ngưỡng nhất định.

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

[Quadtree](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees) có vẻ hoàn hảo cho trường hợp sử dụng của chúng ta: chúng ta có thể cập nhật Quadtree mỗi khi nhận được cập nhật vị trí mới từ tài xế. Để giảm tải cho các server quadtree, chúng ta có thể dùng một data store trong bộ nhớ như [Redis](https://redis.io) để cache các cập nhật mới nhất. Và khi áp dụng các thuật toán ánh xạ như [đường cong Hilbert](https://en.wikipedia.org/wiki/Hilbert_curve), chúng ta có thể thực hiện range query hiệu quả để tìm tài xế gần khách hàng.

**Còn về race condition thì sao?**

Race condition có thể dễ dàng xảy ra khi số lượng lớn khách hàng cùng yêu cầu chuyến xe đồng thời. Để tránh điều này, chúng ta có thể bọc logic ghép chuyến trong một [Mutex](<https://en.wikipedia.org/wiki/Lock_(computer_science)>) để tránh mọi race condition. Hơn nữa, mọi hành động nên có bản chất transactional.

_Để biết thêm chi tiết, tham khảo [Transactions](https://karanpratapsingh.com/courses/system-design/transactions) và [Distributed Transactions](https://karanpratapsingh.com/courses/system-design/distributed-transactions)._

**Làm thế nào để tìm những tài xế tốt nhất gần đó?**

Khi đã có danh sách tài xế gần đó từ các quadtree server, chúng ta có thể thực hiện một kiểu xếp hạng dựa trên các tham số như điểm đánh giá trung bình, mức độ liên quan, phản hồi của khách hàng trước đó, v.v. Điều này cho phép chúng ta gửi thông báo đến các tài xế khả dụng tốt nhất trước.

**Xử lý nhu cầu cao**

Trong trường hợp nhu cầu cao, chúng ta có thể dùng khái niệm Surge Pricing. Surge pricing là phương pháp định giá động trong đó giá được tăng tạm thời để phản ứng với nhu cầu tăng và nguồn cung hạn chế. Mức giá tăng này có thể được cộng vào giá cơ bản của chuyến đi.

_Để biết thêm chi tiết, tìm hiểu [surge pricing hoạt động như thế nào](https://www.uber.com/us/en/drive/driver-app/how-surge-works) với Uber._

### Thanh toán (Payments)

Xử lý thanh toán ở quy mô lớn là một thách thức, để đơn giản hóa hệ thống, chúng ta có thể dùng một bên xử lý thanh toán thứ ba như [Stripe](https://stripe.com) hoặc [PayPal](https://www.paypal.com). Sau khi thanh toán hoàn tất, bên xử lý thanh toán sẽ chuyển hướng người dùng trở lại ứng dụng của chúng ta, và chúng ta có thể thiết lập một [webhook](https://en.wikipedia.org/wiki/Webhook) để thu thập toàn bộ dữ liệu liên quan đến thanh toán.

### Notifications

Push notification sẽ là một phần không thể thiếu của nền tảng chúng ta. Chúng ta có thể dùng message queue hoặc message broker như [Apache Kafka](https://kafka.apache.org) cùng với notification service để gửi yêu cầu đến [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) hoặc [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications), các dịch vụ này sẽ xử lý việc phân phối push notification đến thiết bị của người dùng.

_Để biết thêm chi tiết, tham khảo thiết kế hệ thống [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications), nơi chúng ta thảo luận chi tiết về push notification._

## Detailed design

Đã đến lúc thảo luận chi tiết các quyết định thiết kế của chúng ta.

### Data Partitioning

Để mở rộng các database theo chiều ngang, chúng ta cần phân vùng dữ liệu. Horizontal partitioning (hay [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) có thể là một bước đầu tốt. Chúng ta có thể shard database dựa trên các [sơ đồ phân vùng](https://karanpratapsingh.com/courses/system-design/sharding#partitioning-criteria) hiện có hoặc theo khu vực. Nếu chia các vị trí thành các khu vực, ví dụ theo mã bưu chính, chúng ta có thể lưu hiệu quả toàn bộ dữ liệu của một khu vực trên một node cố định. Nhưng cách này vẫn có thể gây phân phối dữ liệu và tải không đều, chúng ta có thể giải quyết bằng [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_Để biết thêm chi tiết, xem [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) và [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Metrics và Analytics

Ghi nhận analytics và metrics là một trong những yêu cầu mở rộng của chúng ta. Chúng ta có thể thu thập dữ liệu từ các service khác nhau và chạy analytics trên dữ liệu đó bằng [Apache Spark](https://spark.apache.org), một analytics engine hợp nhất mã nguồn mở để xử lý dữ liệu quy mô lớn. Ngoài ra, chúng ta có thể lưu các metadata quan trọng trong table views để tăng thêm điểm dữ liệu cho hệ thống.

### Caching

Trong một nền tảng dựa trên dịch vụ định vị, caching rất quan trọng. Chúng ta phải có khả năng cache các vị trí gần đây của khách hàng và tài xế để truy xuất nhanh. Chúng ta có thể dùng các giải pháp như [Redis](https://redis.io) hoặc [Memcached](https://memcached.org), nhưng chính sách loại bỏ cache nào sẽ phù hợp nhất với nhu cầu của chúng ta?

**Nên dùng chính sách loại bỏ cache nào?**

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) có thể là một chính sách tốt cho hệ thống này. Theo chính sách này, key ít được sử dụng gần đây nhất sẽ bị loại bỏ trước.

**Xử lý cache miss như thế nào?**

Bất cứ khi nào có cache miss, server có thể truy cập trực tiếp database và cập nhật cache với các mục mới.

_Để biết thêm chi tiết, xem [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

## Xác định và giải quyết các điểm nghẽn

![uber-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-advanced-design.png)

Hãy xác định và giải quyết các điểm nghẽn như điểm lỗi đơn lẻ trong thiết kế:

- "Điều gì xảy ra nếu một trong các service bị crash?"
- "Chúng ta sẽ phân phối lưu lượng giữa các thành phần như thế nào?"
- "Làm thế nào để giảm tải cho database?"
- "Làm thế nào để cải thiện tính sẵn sàng của cache?"
- "Làm thế nào để hệ thống thông báo của chúng ta vững chắc hơn?"

Để làm cho hệ thống kiên cường hơn, chúng ta có thể làm những việc sau:

- Chạy nhiều instance của mỗi service.
- Đưa [load balancer](https://karanpratapsingh.com/courses/system-design/load-balancing) vào giữa client, server, database và cache server.
- Dùng nhiều read replica cho database.
- Nhiều instance và replica cho distributed cache.
- Việc gửi đúng một lần (exactly once delivery) và thứ tự thông điệp là thách thức trong hệ thống phân tán, chúng ta có thể dùng một [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) chuyên dụng như [Apache Kafka](https://kafka.apache.org) hoặc [NATS](https://nats.io) để làm hệ thống thông báo vững chắc hơn.

# Bước tiếp theo

Chúc mừng, bạn đã hoàn thành khóa học!

Bây giờ bạn đã biết các kiến thức nền tảng của System Design, dưới đây là một số tài nguyên bổ sung:

- [Distributed Systems](https://www.youtube.com/watch?v=UEAMfLPZZhE&list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) (của Dr. Martin Kleppmann)
- [System Design Interview: An Insider's Guide](https://www.amazon.in/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Microservices](https://microservices.io) (của Chris Richardson)
- [Serverless computing](https://en.wikipedia.org/wiki/Serverless_computing)
- [Kubernetes](https://kubernetes.io)

Bạn cũng nên chủ động theo dõi các engineering blog của những công ty đang áp dụng những gì chúng ta đã học vào thực tế ở quy mô lớn:

- [Microsoft Engineering](https://engineering.microsoft.com)
- [Google Research Blog](http://googleresearch.blogspot.com)
- [Netflix Tech Blog](http://techblog.netflix.com)
- [AWS Blog](https://aws.amazon.com/blogs/aws)
- [Facebook Engineering](https://www.facebook.com/Engineering)
- [Uber Engineering Blog](http://eng.uber.com)
- [Airbnb Engineering](http://nerds.airbnb.com)
- [GitHub Engineering Blog](https://github.blog/category/engineering)
- [Intel Software Blog](https://software.intel.com/en-us/blogs)
- [LinkedIn Engineering](http://engineering.linkedin.com/blog)
- [Paypal Developer Blog](https://medium.com/paypal-engineering)
- [Twitter Engineering](https://blog.twitter.com/engineering)

Cuối cùng, hãy tình nguyện tham gia các dự án mới trong công ty và học hỏi từ các kỹ sư cao cấp và kiến trúc sư để tiếp tục nâng cao kỹ năng system design của bạn.

Tôi hy vọng khóa học này là một trải nghiệm học tập tuyệt vời. Tôi rất mong nhận được phản hồi từ bạn.

Chúc bạn mọi điều tốt đẹp trên hành trình học tập tiếp theo!

# Tài liệu tham khảo

Dưới đây là các tài liệu đã được tham khảo khi xây dựng khóa học này.

- [Cloudflare learning center](https://www.cloudflare.com/learning)
- [IBM Blogs](https://www.ibm.com/blogs)
- [Fastly Blogs](https://www.fastly.com/blog)
- [NS1 Blogs](https://ns1.com/blog)
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview)
- [Grokking Microservices Design Patterns](https://www.designgurus.io/course/grokking-microservices-design-patterns)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [AWS Blogs](https://aws.amazon.com/blogs)
- [Architecture Patterns by Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns)
- [Martin Fowler](https://martinfowler.com)
- [PagerDuty resources](https://www.pagerduty.com/resources)
- [VMWare Blogs](https://blogs.vmware.com/learning)

_Tất cả các sơ đồ được vẽ bằng [Excalidraw](https://excalidraw.com) và có sẵn [tại đây](https://github.com/karanpratapsingh/system-design/tree/main/diagrams)._
