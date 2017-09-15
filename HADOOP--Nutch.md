

1. Nutch 다운합니다.

- 파일명 : apache-nutch-1.6-bin.tar.gz

- http://nutch.apache.org/


2, 압축을 풀고 nutch위치를 변경합니다.

- 다운로드 폴더로 이동후 nutch의 압축을 풀어줍니다.

- nutch의 폴더명이 너무 길기에 폴더명을 변경합니다.

- nutch가 이동할 디렉토리를 생성하고 위치를 변경합니다.

$ cd /home/dnon/다운로드

$ tar -xvf apache-nutch-1.6-bin.tar.gz

$ mv apache-nutch-1.6 nutch-1.6

$ mkdir /home/dnon/nutch

$ mv nutch-1.6 /home/dnon/nutch/


3. nutch 환경 변수를 설정합니다.

- .profile 에 아래의 내용을 추가/적용하고, 동작여부를 확인합니다.

$ cd

$ vi .profile

export NUTCH_HOME=/home/dnon/nutch/nutch-1.6
export PATH=${PATH}:${NUTCH_HOME}/bin

$ source .profile

$ nutch


4. nutch 실행시 적용될 XML파일을 수정합니다.

- $ cd $NUTCH_HOME/conf


- $ vi nutch-site.xml

  <property>
    <name>http.agent.name</name>
    <value>crawling by DNON</value>
  </property>


- $ vi regex-urlfilter.txt
- regex-urlfilter.txt파일 하단의 내용을 아래와 같이 변경합니다.

- "-" 로 시작되는 부분은 크롤링시 제외할 형식

- "+"로 시작하는 부분은 크롤링시 적용될 형식

# accept anything else
+^http://([a-z0-9]*\.)*nutch.apache.org/


5. 크롤링시 검색할 사이트의 목록을 정의합니다.

- NUTCH_HOME에 urls 디렉토리를 생성합니다.

- urls 디렉토리에 내용이 http://nutch.apache.org/ 인 seed.txt 파일을 생성합니다.

$ mkdir $NUTCH_HOME/urls

$ cd $NUTCH_HOME/urls

$ cat >> seed.txt

http://nutch.apache.org/

Ctrl + c


6. 크롤링을 실행합니다.

- $ bin/nutch crawl <url디렉토리> -dir <결과가 저장될 경로> -depth <대상페이지로부터 연결될 링크의 깊이> -topN <각 Depth에서 검색될 페이지의 최대 수>

- 시간이 좀 걸립니다.

$ cd $NUTCH_HOME

$ bin/nutch crawl urls -dir crawl -depth 3 -topN 5



7. 결과를 확인합니다.

$ cd $NUTCH_HOME

$ bin/nutch readdb crawl/crawldb - stats


출처: http://whybk.tistory.com/4 [궁금해 하지 말자]