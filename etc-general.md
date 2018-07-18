* bash_profile
  <pre>
  export CLICOLOR=1
  export LSCOLORS=ExGxBxDxCxEgEdxbxgxcxd
  alias l="ls -l"
  alias ll="ls -al"
  </pre>

* sublime text 3
  - package control
    <pre>
    import urllib.request,os,hashlib; h = '6f4c264a24d933ce70df5dedcf1dcaee' + 'ebe013ee18cced0ef93d5f746d80ef60'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
    </pre>
  - vi mode
    <pre>
    "ignored_packages":	[""],
    "vintage_start_in_command_mode": true
    </pre>
    - `defaults write com.sublimetext.3 ApplePressAndHoldEnabled -bool false`

* centOS 7에 tomcat 설치하기
  * https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-centos-7
  * 위 사이트 참조.
  * tomcat은 'http://tomcat.apache.org/download-80.cgi' 여기서 tar.gz 파일로 받기...
  * 다 하고 나면 포트를 풀어주는 작업을 해야 함. 그건 다음 경로에서 참조...
    - https://stackoverflow.com/questions/11919378/tomcat-starts-without-errors-but-not-listening-on-8080
    - https://stackoverflow.com/questions/24756240/how-can-i-use-iptables-on-centos-7
    - 요약하자면 iptables-services를 설치하고, iptables 파일을 바꿔서 서비스 재시작...

* centOS 7에 mariadb 설치하기
  * https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-centos-7
  * 위 사이트 참조. 요약하자면...
    - `sudo yum install mariadb-server` MariaDB 설치
    - `sudo systemctl start mariadb` MariaDB 서비스 시작
    - `sudo systemctl enable mariadb` 부팅시 자동 시작으로 설정
    - `sudo mysql_secure_installation` 계정 및 보안 등등 설치. root 비밀번호를 제외한 대부분은 ENTER 만 치면 됨.
    - `mysqladmin -u root -p version` 설치 확인.

* eclipse에서 dev-stage 환경변수 설정하는 방법
  * 메뉴. `Run > Run Configuration...`
  * 왼쪽 `Apache Tomcat > Tomcat Server` 선택
  * `Environment` 탭 선택
  * Variable : `SERVER_INDICATOR`
  * Value : `alpha`

* tomcat에서 dev-stage 환경변수 설정하는 방법
  * /opt/tomcat/bin/catalina.sh 파일안에 다음 라인 추가.
  * `JAVA_OPTS="$JAVA_OPTS -server -DSERVER_INDICATOR=alpha"`
  * 이렇게 하면 SERVER_INDICATOR 변수에 'alpha'라는 값이 들어감.
  * java에서는 `System.getProperty("SERVER_INDICATOR");` 이렇게 해서 값을 가져올 수 있음.

* 로그 보기
  * 일단은... /opt/tomcat/logs/catalina.out 파일에서 로그들을 읽어올 수 있음...
  * 실시간 보기는 `sudo tail -f /opt/tomcat/logs/catalina.out`

* ssh 관련 유용한 방법
  * 사전에 테스트 서버에 ssh 키를 등록해놓으면 비번 입력하는 것을 줄일 수 있음.
    - 관련 사이트 : https://serverfault.com/questions/241588/how-to-automate-ssh-login-with-password
    - 요약하자면...
    - 키 생성 (없는 경우) `ssh-keygen -t rsa -b 2048`
    - 키 등록 `ssh-copy-id noblapp@172.30.1.15`
    - 윈도우는 ssh-copy-id가 없음 참고-> https://isabelcastillo.com/copy-ssh-public-key-to-server-without-ssh-copy-id
  * 추가로 sudo 명령시에 password 없애는 방법
    - `/etc/sudoers` 파일 수정.
    - `%noblapp        ALL=(ALL)       NOPASSWD: ALL` 추가
    - 위에서 `noblapp`은 그룹 이름
