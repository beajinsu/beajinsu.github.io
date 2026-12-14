---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **Ph.D. in Economics, The Ohio State University**, 2020  
  *(Advisor: John H. Kagel)*
* **M.A. in Economics, The Ohio State University**, 2015
* **M.A. in Economics, Yonsei University**, 2014
* **B.A. in Economics, Yonsei University**, *Magna Cum Laude*, 2012

Work experience
======
* **Korea Institute of Finance**,  2024 – present
  * Associate Research Fellow

* **Korea Institute of Public Finance**,  2020 – 2024  
  * Associate Research Fellow
  * Team Manager, Public Policy Research Team 2
  * Team Manager, Fiscal System Analysis Team

* **KEPCO Economy & Management Research Institute**, 2013 – 2014  
  * Junior Researcher
  * long-term electricity demand estimation team

<!-- 자동으로 모아서 보여주는 방식 -->

Journal Publications
======
<!-- ─────────────── Publications (특정 카테고리만) ─────────────── -->
{% comment %}
  보여줄 카테고리 목록을 파이프(|)로 구분해 한 줄에 적습니다.
  필요에 따라 마음대로 추가 · 삭제하세요.
{% endcomment %}

{% assign cv_pub_cats = "manuscripts|other_pubs|books" | split:"|" %}
  <ul>
  {% for post in site.publications reversed %}
    {% unless cv_pub_cats contains post.category %}{% continue %}{% endunless %}
    {% include archive-single-cv.html %}
  {% endfor %}
  </ul>

Talks
======
* 2026 Korea–Viet Nam Financial Cooperation Forum, "Faster, Cheaper, More Inclusive: Payment Modernization and Cross-Border Connectivity", Hanoi, Viet Nam [Program](https://www.cifc.or.kr/calendar/view?seq=506&appPageGubun=L&menuId=MENU00377&lang=ENG)
* 2025 제 3회 기후재정포럼 세미나 : 기후재정, 어떻게 조달할 것인가 [매거진한경](https://magazine.hankyung.com/business/article/202509117659b)
* 2025 제5차 지속가능경제 정책협의회 [한국경제](https://www.hankyung.com/article/202505204470i) 
* 2024 재생에너지 생산·사용 활성화 심포지엄 [세정신문](https://www.taxtimes.co.kr/news/article.html?no=264890)
* 2024 Summer Conference of the Korea Academic Society of Industrial Organization, Kyoto, Japan [Program](/files/KASIO2024_Summer_Conference_Program.pdf)
* 2023 Australia-Korea Tax Symposium, Seoul, Republic of Korea [Program](https://crawford.anu.edu.au/sites/default/files/2025-02/program%20for%20web.pdf)
* 2023 Asia-Pacific Economic Science Association Meeting, Seoul, Republic of Korea [Program](/files/APESA2023_Program.pdf)
* 2021 Microeconomic Theory Seminar, Korea University, Seoul, South Korea [Program](https://econ2.korea.ac.kr/econ/seminar/micro.do?mode=view&articleNo=349842)
* 2021 Annual Society for the Advancement of Economic Theory Conference, Seoul, South Korea [Program](https://saet.uiowa.edu/conferences/saet2021/)
* 2021 Korea’s Allied Economic Associations Annual Meeting [Program](https://kea.ne.kr/kor/article/ATCLd2c59266e/1120)
* 2019 Economic Science Association North American Meeting, Los Angeles, CA [Program](https://drive.google.com/file/d/1EtGq7AxAAm9OpY7E-6ehekNfXeaURsCC/view)
* 2019 Nanjing International Conference on Game Theory
* 2019 Stony Brook International Conference on Game Theory, Stony Brook, NY [Program](https://gtcenter.org/wp-content/uploads/2022/02/IC2019-Stony-Brook-Center-for-Game-Theory-gtcenter.org_.pdf)
* Summer School of Econometric Society in Singapore, 2018 [Program](https://imsarchives.nus.edu.sg/oldwww2/events/2018/dyna/vl.html)
* 2018 Midwest Economic Association Annual Meeting, Evanston, IL [Program](https://mea.sites.grinnell.edu/wp-content/uploads/2021/05/2018-program-final-print-copy.pdf)
* 2018 Annual International Industrial Organization Conference, Indianapolis, IN [Program](https://editorialexpress.com/conference/IIOC2018/program/IIOC2018.html)
* 2017 Economic Science Association North American Meeting, Richmond, VA [Program](/files/ESA2017_Preliminary_Program.pdf)
* 2017 Midwest Economic Association Annual Meeting, Cincinnati, OH [Program](https://mea.sites.grinnell.edu/wp-content/uploads/2024/07/Final-program-3-23-17.pdf)
* 2017 Midwest Graduate Student Summit on Applied Economics and Regional Science, Columbus, OH
  
Teaching
======
* **The Ohio State University**, Teaching Assistant
  * Graduate Micro Theory 2B: Spring 2016, Spring 2017, Spring 2018
  * Principles of Macroeconomics: Fall 2016
  * Graduate Microeconomics, Departmental Tutor: Summer 2016
  * Principles of Microeconomics: Fall 2015
  
Service and leadership
======
* Refereeing
  * Journal of Money & Finance (금융연구)
  * Experimental Economics
  * Eastern Economic Journal
  * Telecommunications Policy
  * Journal of Economics & Management Strategy
  * Social Choice and Welfare
  * The Korea Local Administration Review (지방행정연구)
  * Journal of Institutional and Theoretical Economics
  * East Asian Economic Review