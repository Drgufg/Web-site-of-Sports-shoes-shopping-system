本项目题目为"球鞋商城管理系统"，是一个基于Java Web技术栈开发的B2C电商平台系统。随着运动鞋消费市场的持续升温，消费者对于正品球鞋购买渠道的需求日益增长，传统线下门店受限于地域和时间，已无法满足年轻消费者随时随地购物的需求。
本系统旨在搭建一个集商品展示、在线购物、订单管理、数据分析于一体的球鞋电商平台，为消费者提供便捷的购物体验，同时为商家提供完善的后台管理与数据决策支持。
系统主要面向两类用户：普通消费者和平台管理员。普通消费者可以在前台进行商品浏览、分类筛选、关键词搜索、查看商品详情、加入购物车、下单支付、查看订单、发表评论等操作；管理员登录后台后可以进行商品管理、会员管理、订单管理、评论管理、库存管理，以及查看数据可视化看板，实时掌握平台运营状况。
系统前台采用JSP+ECharts实现页面渲染与数据可视化，后端采用Servlet+Spring JDBCTemplate+Druid连接池处理业务逻辑与数据访问，数据库使用MySQL存储用户、商品、订单、评论等核心数据。系统特色功能包括：基于RFM模型的用户价值分层分析、13张多维度数据可视化图表、模拟Spark MLlib协同过滤的"猜你喜欢"个性化推荐、智能销售建议自动生成、Excel数据分析报告一键导出、30秒自动刷新实时监控等。

<img width="963" height="545" alt="{D0772872-8D24-42DD-8C2A-8F2626966F49}" src="https://github.com/user-attachments/assets/94b06c6a-ce36-42b3-bf6f-768d3591edee" />
<img width="1632" height="992" alt="{F2D066D2-634C-4E63-A04F-CE929D967F76}" src="https://github.com/user-attachments/assets/006b9746-eb14-446d-a53d-3dd528a53c6f" />
<img width="1916" height="700" alt="{1AFD0367-11C1-4035-BB43-5B60533E13DD}" src="https://github.com/user-attachments/assets/9732a727-6a52-4781-996f-c87629ad4be3" />
<img width="1740" height="972" alt="{1281FF1E-AEB2-47BF-B5E0-75976DC4830E}" src="https://github.com/user-attachments/assets/298dafb7-ae9a-48fd-8bb5-900284eab58a" />
<img width="1714" height="974" alt="{EC633B56-0972-40D6-8382-29EB16D476D1}" src="https://github.com/user-attachments/assets/a2d32c0f-0943-45c9-8348-7f28531cae4b" />
<img width="1702" height="982" alt="{D22DA447-23F1-4532-8F60-F3C88A9BC020}" src="https://github.com/user-attachments/assets/5d232e8d-26df-4a07-95b3-8ac9c8a98e42" />
<img width="1715" height="986" alt="{06ACAF3B-BE1C-40E5-ACD6-B5D7761DD490}" src="https://github.com/user-attachments/assets/a4144f8e-1953-49be-92f7-bd6caffd6791" />
<img width="617" height="220" alt="15" src="https://github.com/user-attachments/assets/aa0c9398-e1c8-469c-af9e-20515af9fac5" />
<img width="1719" height="981" alt="{21C88D74-F263-4CFF-8A56-3E1C8259816B}" src="https://github.com/user-attachments/assets/f9255422-241f-484f-b2ae-b279a0f1b562" />
<img width="1744" height="949" alt="{6426E4D3-91F3-45FC-9F98-3572DC5479E6}" src="https://github.com/user-attachments/assets/f6ed06eb-4c90-4a75-9a99-e0bfe3ec581f" />
<img width="1640" height="527" alt="{175C9498-C1AD-4F45-8EA8-11F13153FAA5}" src="https://github.com/user-attachments/assets/9fb3df16-e436-4001-939d-65bb82901c8f" />
<img width="1642" height="577" alt="{2D3F3B82-A89B-4C9E-B07F-3A30B1C016AE}" src="https://github.com/user-attachments/assets/c75dd914-2a7d-4c2e-b397-7b76f432d047" />
<img width="1721" height="971" alt="{A6F67E09-1884-4C7F-A4C1-3082E39F13AC}" src="https://github.com/user-attachments/assets/48f6c817-a562-440a-9c28-729bc4dac84d" />


项目核心功能清单
  前台功能：用户注册登录、商品浏览与搜索、分类筛选、商品详情、购物车管理、
           下单支付、订单查询、商品评论、猜你喜欢个性化推荐
  后台功能：管理员登录、商品管理（增删改查）、会员管理、订单管理、评论管理、
           库存管理、数据可视化看板（13张图表）、RFM用户价值分层、转化漏斗、
           智能销售建议、Excel报告一键导出、30秒自动刷新监控

项目技术栈
  前端：JSP + EL表达式 + JSTL + ECharts 5.4.3 + CSS3
  后端：Java Servlet 3.1 + Spring JDBC Template 4.2.4 + Druid 1.0.9
  数据库：MySQL 5.1.47
  报表导出：Apache POI 4.1.2
  服务器：Tomcat 9.0.115
  JDK版本：JDK 1.8
  构建工具：Maven





