## NAME

nft - 패킷 필터링 및 분류를 위한 nftables 프레임워크의 관리 도구

## SYNOPSIS

<pre>
<strong>nft</strong> [ <strong>-nNscaeSupyjt</strong> ] [ <strong>-I</strong> <em>directory</em> ] [ <strong>-f</strong> <em>filename</em> | <strong>-i</strong> | <em>cmd</em> ...]
<strong>nft -h</strong>
<strong>nft -v</strong>
</pre>

## DESCRIPTION

nft는 리눅스 커널 nftables 프레임워크의 패킷 필터링 및 분류 규칙을 설정하고 관리하고 조사하는 데 쓰는 명령행 도구다. 그 리눅스 커널 서브시스템을 nf_tables라고 하는데, 여기서 'nf'는 Netfilter를 나타낸다.

## OPTIONS

옵션 요약 전체를 보려면 `nft --help`를 실행하면 된다.

<dl>
<dt><code>-h</code>, <code>--help</code></dt>
<dd>도움말 메시지와 전체 옵션을 보여 준다.</dd>

<dt><code>-v</code>, <code>--version</code></dt>
<dd>버전을 보여 준다.</dd>

<dt><code>-n</code>, <code>--numeric</code></dt>
<dd>출력을 완전히 숫자로만 찍는다.</dd>

<dt><code>-s</code>, <code>--stateless</code></dt>
<dd>규칙과 상태 객체의 상태 정보를 생략한다.</dd>

<dt><code>-N</code>, <code>--reversedns</code></dt>
<dd>DNS 역질의를 통해 IP 주소를 이름으로 변환한다. 네트워크 트래픽을 발생시키므로 목록 표시가 느려질 수 있다.</dd>

<dt><code>-S</code>, <code>--service</code></dt>
<dd><code>/etc/services</code>에 정의된 대로 포트 번호를 서비스 이름으로 변환한다.</dd>

<dt><code>-u</code>, <code>--guid</code></dt>
<dd><code>/etc/passwd</code> 및 <code>/etc/group</code>에 정의된 대로 숫자로 된 UID/GID를 이름으로 변환한다.</dd>

<dt><code>-p</code>, <code>--numeric-protocol</code></dt>
<dd>제4계층 프로토콜을 숫자로 표시한다.</dd>

<dt><code>-y</code>, <code>--numeric-priority</code></dt>
<dd>기본 체인 우선순위를 숫자로 표시한다.</dd>

<dt><code>-c</code>, <code>--check</code></dt>
<dd>변경 사항을 실제 적용하지 않고 명령 유효성만 확인한다.</dd>

<dt><code>-a</code>, <code>--handle</code></dt>
<dd>출력 내용에서 객체 핸들을 보여 준다.</dd>

<dt><code>-e</code>, <code>--echo</code></dt>
<dd><code>add</code>나 <code>insert</code>, <code>replace</code> 명령으로 룰셋에 항목을 집어넣을 때 <code>nft monitor</code>처럼 알림을 찍는다.</dd>

<dt><code>-j</code>, <code>--json</code></dt>
<dd>JSON 형식으로 출력한다. 스키마 설명은 <code>libnftables-json(5)</code>을 보라.</dd>

<dt><code>-I</code>, <code>--includepath directory</code></dt>
<dd>포함 파일을 찾을 디렉터리 목록에 디렉터리 <code>directory</code>를 추가한다. 이 옵션은 여러 번 지정할 수 있다.</dd>

<dt><code>-f</code>, <code>--file filename</code></dt>
<dd>

<code>filename</code>에서 입력을 읽어 들인다. <code>filename</code>이 <code>-</code>이면 stdin에서 읽는다.
</dd>

<dt><code>-i</code>, <code>--interactive</code></dt>
<dd>대화형 readline CLI에서 입력을 읽어 들인다. <code>quit</code>으로 빠져나갈 수 있다. EOF 표시를 쓸 수도 있는데, 보통 CTRL-D이다.</dd>

<dt><code>-T</code>, <code>--numeric-time</code></dt>
<dd>시각, 요일, 시간 값을 숫자로 보인다.</dd>

<dt><code>-t</code>, <code>--terse</code></dt>
<dd>출력에서 집합 내용물을 생략한다.</dd>
</dl>

## 입력 파일 형식

### 구문 규약

행 단위로 입력을 파싱 한다. 개행 문자 바로 앞의 행 마지막 문자가 따옴표로 감싸지 않은 백슬래시(\\)일 때는 다음 행을 계속 이어진 것처럼 처리한다. 한 행에서 여러 명령을 세미콜론(;)으로 구분할 수 있다.

해시 기호(#)로 주석이 시작된다. 그 행의 나머지 문자들을 모두 무시한다.

식별자는 알파벳 문자(a-z,A-Z)로 시작해서 0개 이상의 알파벳 문자(a-z,A-Z), 숫자(0-9), 슬래시(/), 백슬래시(\\), 밑줄(\_), 마침표(.) 문자가 온다. 다른 문자를 쓰거나 키워드와 충돌하는 식별자는 큰따옴표(")로 감싸 줘야 한다.

### 파일 포함하기

<pre>
<strong>include</strong> <em>filename</em>
</pre>

`include` 문을 써서 다른 파일을 포함할 수 있다. 포함 파일을 찾을 디렉터리들을 `-I`/`--includepath` 옵션으로 지정할 수 있다. 또한 경로 앞에 './'를 붙여서 현재 작업 디렉터리에 위치한 파일을 (즉 상대 경로로) 포함하도록 강제하거나 '/'를 써서 절대 경로로 파일 위치를 나타낼 수도 있다.

`-I`/`--includepath`를 지정하지 않으면 nft는 컴파일 시점에 지정된 기본 디렉터리를 이용한다. `-h`/`--help` 옵션을 통해 그 기본 디렉터리를 알아낼 수 있다.

include 문은 일반적인 셸 와일드카드 기호(\*,?,[])를 지원한다. include 문에 와일드카드 기호를 쓴 경우에는 include 문에 일치하는 파일이 없어도 오류가 아니다. 그래서 `include "/etc/firewall/rules/*"` 같은 문으로 포함한 디렉터리가 비어 있을 수도 있다. 와일드카드에 걸린 항목들은 알파벳 순서로 올라온다. 마침표(.)로 시작하는 파일은 include 문에 걸리지 않는다.

### 심볼 변수

<pre>
<strong>define</strong> <em>variable</em> = <em>expr</em>
<strong>$variable</strong>
</pre>

`define` 문을 써서 심볼 변수를 정의할 수 있다. 변수 참조는 식이며 이를 이용해 다른 변수를 초기화 할 수 있다. 정의 유효 범위는 현재 블록과 그 안에 포함된 모든 블록이다.

##### 심볼 변수 사용하기

```
define int_if1 = eth0
define int_if2 = eth1
define int_ifs = { $int_if1, $int_if2 }

filter input iif $int_ifs accept
```

## 주소 패밀리

주소 패밀리에 따라 어떤 종류의 패킷이 처리되는지 정해진다. 각 주소 패밀리별로 커널 패킷 처리 경로의 특정 지점들에 소위 훅이 있어서 그 훅에 대한 규칙이 존재하면 nftables를 호출한다.

<dl>
<dt><code>ip</code></dt>
<dd>IPv4 주소 패밀리</dd>
<dt><code>ip6</code></dt>
<dd>IPv6 주소 패밀리</dd>
<dt><code>inet</code></dt>
<dd>인터넷(IPv4/IPv6) 주소 패밀리</dd>
<dt><code>arp</code></dt>
<dd>ARP 주소 패밀리, IPv4 ARP 패킷 처리</dd>
<dt><code>bridge</code></dt>
<dd>브리지 주소 패밀리, 브리지 장치를 통과하는 패킷 처리</dd>
<dt><code>netdev</code></dt>
<dd>netdev 주소 패밀리, 진입점에서 패킷 처리</dd>
</dl>

모든 nftables 객체는 주소 패밀리별 네임스페이스 안에 존재하며, 그래서 모든 식별자에는 주소 패밀리가 포함돼 있다. 주소 패밀리 없이 식별자를 지정하면 기본적으로 `ip` 패밀리를 쓴다.

### IPv4/IPv6/Inet 주소 패밀리

IPv4/IPv6/Inet 주소 패밀리는 IPv4 패킷, IPv6 패킷, 그리고 두 종류 모두를 다룬다. 네트워크 스택의 패킷 처리 단계 다섯 곳에 훅이 있다.

표 1: IPv4/IPv6/Inet 주소 패밀리 훅

| 훅          | 설명 |
| ----------- | ---- |
| prerouting  | 시스템에 들어오는 모든 패킷이 prerouting 훅에서 처리된다. 라우팅 처리 전에 호출되며 이르게 필터링을 하거나 라우팅에 영향을 주는 패킷 속성을 바꾸는 데 쓰인다. |
| input       | 로컬 시스템으로 전달되는 패킷이 input 훅에서 처리된다. |
| forward     | 다른 호스트로 전달되는 패킷이 forward 훅에서 처리된다. |
| output      | 로컬 프로세스가 보내는 패킷이 output 훅에서 처리된다. |
| postrouting | 시스템을 떠나는 모든 패킷이 postrouting 훅에서 처리된다. |

### ARP 주소 패밀리

ARP 주소 패밀리는 시스템이 받고 보내는 ARP 패킷들을 다룬다. 클러스터링을 위해 ARP 패킷을 조작하는 데 흔히 쓴다.

표 2: ARP 주소 패밀리 훅

| 훅     | 설명 |
| ------ | ---- |
| input  | 로컬 시스템으로 전달되는 패킷이 input 훅에서 처리된다. |
| output | 로컬 시스템에서 보내는 패킷이 output 훅에서 처리된다. |

### 브리지 주소 패밀리

브리지 주소 패밀리는 브리지 장치를 통과하는 이더넷 패킷을 다룬다.

지원하는 훅 목록은 위의 IPv4/IPv6/Inet 주소 패밀리와 동일하다.

### Netdev 주소 패밀리

Netdev 주소 패밀리는 진입점(ingress)에서 패킷을 처리한다.

표 3: Netdev 주소 패밀리 훅

| 훅      | 설명 |
| ------- | ---- |
| ingress | 시스템에 들어오는 모든 패킷이 이 훅에서 처리된다. 제3계층 프로토콜 핸들러 전에 호출되며 이른 필터링이나 폴리싱에 쓸 수 있다. |

## 룰셋

<pre>
{<strong>list</strong> | <strong>flush</strong>} <strong>ruleset</strong> [<em>family</em>]
</pre>

현재 커널 내에 위치한 테이블, 체인 등의 세트 전체를 나타내는 데 `ruleset` 키워드를 쓴다. 다음 `ruleset` 명령이 있다.

<dl>
<dt><code>list</code></dt>
<dd>사람이 읽기 좋은 형식으로 룰셋을 출력한다.</dd>

<dt><code>flush</code></dt>
<dd>룰셋 전체를 비운다. iptables와 달리 모든 테이블과 그 안에 담긴 모든 걸 제거한다는 점에 유의해야 한다. 실질적으로 빈 룰셋이 되며, 어떤 패킷 필터링도 일어나지 않게 되므로 커널에서는 수신한 모든 유효 패킷을 받아들인다.</dd>
</dl>

`list`와 `flush`를 특정 주소 패밀리로 한정할 수도 있다. 유효한 패밀리 이름의 목록은 위의 "주소 패밀리" 절을 보라.

설계상 `list ruleset` 명령의 출력을 `nft -f` 입력으로 쓸 수 있다. 실질적으로 `iptables-save`와 `iptables-restore`에 대응한다.

## 테이블

<pre>
{<strong>add</strong> | <strong>create</strong>} <strong>table</strong> [<em>family</em>] <em>table</em> [<strong>{ flags</strong> <em>flags</em> <strong>; }</strong>]
{<strong>delete</strong> | <strong>list</strong> | <strong>flush</strong>} <strong>table</strong> [<em>family</em>] <em>table</em>
<strong>list tables</strong> [<em>tables</em>]
<strong>delete table</strong> [<em>family</em>] <strong>handle</strong> <em>handle</em>
</pre>

테이블은 체인, 집합, 상태 객체를 담는 컨테이너다. 주소 패밀리와 이름으로 식별된다. 주소 패밀리는 `ip`, `ip6`, `inet`, `arp`, `bridge`, `netdev` 중 하나여야 한다. `inet` 주소 패밀리는 하이브리드 IPv4/IPv6 테이블을 만드는 데 쓰는 가상 패밀리다. `meta expression nfproto` 키워드를 쓰면 패킷이 (IPv4와 IPv6 중) 어느 패밀리 맥락에 있는지 검사할 수 있다. 주소 패밀리를 지정하지 않으면 기본으로 `ip`를 쓴다. add와 create의 유일한 차이는 지정한 테이블이 이미 존재하는 경우에 전자는 오류를 반환하지 않는 반면 `create`은 오류를 반환한다는 점이다.

표 4: 테이블 플래그

| 플래그    | 설명 |
| --------- | ---- |
| `dormant` | 테이블을 더 이상 평가하지 않는다. (기본 체인들을 등록 해제한다.) |

##### 테이블 추가, 변경, 삭제

```
# 대화형으로 nft 시작
nft --interactive

# 새 테이블 생성
create table inet mytable

# 새 기본 체인 추가: 입력 패킷 받기
add chain inet mytable myin { type filter hook input priority 0; }

# 체인에 카운터 하나 추가
add rule inet mytable myin counter

# 테이블을 잠시 비활성화 -- 더는 규칙들이 평가되지 않음
add table inet mytable { flags dormant; }

# 테이블을 다시 활성화
add table inet mytable
```

<dl>
<dt><code>add</code></dt>
<dd>지정한 이름으로 지정한 패밀리에 새 테이블 추가.</dd>
<dt><code>delete</code></dt>
<dd>지정한 테이블 삭제.</dd>
<dt><code>list</code></dt>
<dd>지정한 테이블의 모든 체인 및 규칙 나열.</dd>
<dt><code>flush</code></dt>
<dd>지정한 테이블의 모든 체인 및 규칙 비우기.</dd>
</dl>

## 체인

<pre>
{<strong>add</strong> | <strong>create</strong>} <strong>chain</strong> [<em>family</em>] <em>table</em> <em>chain</em> [<strong>{ type</strong> <em>type</em> <strong>hook</strong> <em>hook</em> [<strong>device</strong> <em>device</em>] <strong>priority</strong> <em>priority</em> <strong>;</strong> [<strong>policy</strong> <em>policy</em> <strong>;</strong>] <strong>}</strong>]
{<strong>delete</strong> | <strong>list</strong> | <strong>flush</strong>} <strong>chain</strong> [<em>family</em>] <em>table chain</em>
<strong>list chains</strong> [<em>family</em>]
<strong>delete chain</strong> [<em>family</em>] <em>table</em> <strong>handle</strong> <em>handle</em>
<strong>rename chain</strong> [<em>family</em>] <em>table chain newname</em>
</pre>

체인은 규칙들을 담는 컨테이너다. 두 가지 종류가 있는데, 기본 체인과 일반 체인이다. 기본 체인은 네트워킹 스택에서 패킷이 진입하는 지점이다. 일반 체인은 점프 대상으로 쓸 수 있으며 규칙들로 구조를 만드는 데 쓴다.

<dl>
<dt><code>add</code></dt>
<dd>지정한 테이블에 새 체인 추가. 훅과 우선순위 값을 지정하면 기본 체인으로 만들어서 네트워킹 스택에 연결한다.</dd>
<dt><code>create</code></dt>
<dd><code>add</code> 명령과 비슷하되 체인이 이미 존재하면 오류를 반환한다.</dd>
<dt><code>delete</code></dt>
<dd>지정한 체인 삭제. 체인에 어떤 규칙도 없어야 하고 점프 대상으로 쓰이고 있지 않아야 한다.</dd>
<dt><code>rename</code></dt>
<dd>지정한 체인의 이름 변경.</dd>
<dt><code>list</code></dt>
<dd>지정한 체인의 모든 규칙 나열.</dd>
<dt><code>flush</code></dt>
<dd>지정한 체인의 모든 규칙 비우기.</dd>
</dl>

기본 체인에선 `type`, `hook`, `priority` 매개변수가 필수다.

표 5: 지원하는 체인 타입

| 타입   | 패밀리        | 훅     | 설명 |
| ------ | ------------- | ------ | ---- |
| filter | 모두          | 모두   | 긴가민가할 때 쓰면 되는 표준 체인 타입. |
| nat    | ip, ip6, inet | prerouting, input, output, postrouting | 이 체인 타입에서는 conntrack 항목에 따라 네트워크 주소 변환을 수행한다. 연결의 첫 번째 패킷만 실제로 이 체인을 거친다. 체인 규칙에서는 일반적으로 생성되는 conntrack 항목의 세부 사항(예를 들어 NAT 문)을 규정한다. |
| route  | ip, ip6       | output | 패킷이 이 체인 타입을 거치고서 허용되는 경우에 IP 헤더의 관련 부분이 변경됐으면 라우트 검색을 새로 수행한다. 이를 이용해 가령 nftables에서 정책 라우팅을 할 수 있다. |

위에 설명한 특별한 경우들(가령 `nat`에서 `forward` 훅을 지원하지 않거나 `route`에서 `output` 훅만 지원하는 것) 외에도 신경 써야 할 특이 사항이 두 가지 더 있다.

* netdev 패밀리는 한 가지 조합, 즉 `filter` 타입에 `ingress` 훅만 지원한다. 또 이 패밀리의 기본 체인에는 `device` 매개변수가 꼭 있어야 하는데, 입력 인터페이스별로 체인이 존재하기 때문이다.

* arp 패밀리는 `input` 훅과 `output` 훅만 지원하며 둘 모두 `filter` 타입에서다.

`priority` 매개변수는 같은 `hook` 값의 체인들을 거치는 순서를 나타내는 부호 있는 정수 값 또는 표준 우선순위 이름을 받는다. 순서는 오름차순이다. 즉 낮은 우선순위 값이 높은 값보다 우선도가 높다.

표준 우선순위 값들 대신 쉽게 기억할 수 있는 이름을 쓸 수 있다. 모든 이름이 각 패밀리의 모든 훅에서 통하는 건 아니지만 (아래 호환성 표 참고) 그래도 그 숫자 값은 체인 우선순위 지정에 사용할 수 있다.

그 이름과 값들은 기본 체인 등록 때 xtables에서 쓰는 우선순위에 따라 정의되고 사용 가능해진다.

대부분의 패밀리에서 같은 값을 쓰지만 브리지는 다른 값을 쓴다. 값과 호환성을 기술하는 다음 두 표를 참고하라.

표 6: 표준 우선순위 이름, 패밀리, 훅 호환성 표

| 이름     | 값   | 패밀리        | 훅          |
| -------- | ---- | ------------- | ----------- |
| raw      | -300 | ip, ip6, inet | 모두        |
| mangle   | -150 | ip, ip6, inet | 모두        |
| dstnat   | -100 | ip, ip6, inet | prerouting  |
| filter   | 0    | ip, ip6, inet, arp, netdev | 모두 |
| security | 50   | ip, ip6, inet | 모두        |
| srcnat   | 100  | ip, ip6, inet | postrouting |

표 7: 브리지 패밀리의 표준 우선순위 이름과 훅 호환성

| 이름   | 값   | 훅          |
| ------ | ---- | ----------- |
| dstnat | -300 | prerouting  |
| filter | -200 | 모두        |
| out    | 100  | output      |
| srcnat | 300  | postrouting |

이 표준 이름에 간단한 산술 연산(더하기와 빼기)을 해서 상대 우선순위를 쉽게 지정할 수도 있다. 가령 `mangle - 5`는 `-155`를 나타낸다. 값을 찍을 때도 표준 값에서 10 넘게 차이가 나지 않으면 그런 식으로 찍는다.

기본 체인에는 체인 `policy`를 설정할 수도 있다. 즉 안에 담긴 규칙들에서 명시적으로 허용하지도 않고 거부하지도 않은 패킷이 어떻게 되는가이다. 지원하는 정책 값은 `accept`(기본)와 `drop`이다.

## 규칙

<pre>
{<strong>add</strong> | <strong>insert</strong>} <strong>rule</strong> [<em>family</em>] <em>table chain</em> [<strong>handle</strong> <em>handle</em> | <strong>index</strong> <em>index</em>] <em>statement</em> ... [<strong>comment</strong> <em>comment</em>]
<strong>replace rule</strong> [<em>family</em>] <em>table chain</em> <strong>handle</strong> <em>handle statement</em> ... [<strong>comment</strong> <em>comment</em>]
<strong>delete rule</strong> [<em>family</em>] <em>table chain</em> <strong>handle</strong> <em>handle</em>
</pre>

지정한 테이블의 체인에 규칙이 추가된다. 패밀리를 지정하지 않으면 ip 패밀리를 쓴다. 일군의 문법 규칙에 따라 식(expression)과 문(statement)이라는 두 가지 요소로 규칙이 구성된다.

add와 insert 명령에서는 선택적으로 위치 지정이 가능한데, 기존 규칙의 `handle`이나 (0에서 시작하는) `index`로 지정한다. 내부적으로는 항상 `handle`로 규칙 위치를 나타내며 `index`에서 변환하는 건 사용자 공간에서 이뤄진다. 때문에 변환이 이뤄진 후 동시에 룰셋 변경이 일어나는 경우 영향이 있을 수도 있다. 즉 참조 대상 규칙 앞에서 규칙이 삽입 내지 삭제되면 실제 규칙 인덱스가 바뀔 수 있다. 그리고 참조 대상 규칙이 삭제되면 유효하지 않은 `handle`을 준 경우처럼 명령을 커널에서 거부한다.

`comment`는 한 단어거나 큰 따옴표(")로 감싼 여러 단어 문자열이며 실제 규칙과 관련된 메모를 하는 데 쓸 수 있다. **주의**: 규칙 추가 시 bash를 쓴다면 따옴표에 이스케이프를 해 줘야 한다. 예: \\"enable ssh for servers\\".

<dl>
<dt><code>add</code></dt>
<dd>문 목록으로 나타낸 새 규칙을 추가. 위치를 지정하지 않으면 지정한 체인에 규칙을 덧붙이고, 지정한 경우에는 지정한 규칙 뒤에 규칙을 삽입한다.</dd>
<dt><code>insert</code></dt>
<dd><code>add</code>와 같되 체인의 처음이나 지정한 규칙 앞에 규칙을 삽입.</dd>
<dt><code>replace</code></dt>
<dd><code>add</code>와 비슷하되 지정한 규칙을 교체.</dd>
<dt><code>delete</code></dt>
<dd>지정한 규칙 삭제.</dd>
</dl>

##### ip 테이블 input 체인에 규칙 추가

```
nft add rule filter output ip daddr 192.168.0.0/24 accept # 'ip filter' 상정
# 같은 명령을 좀 더 길게 쓰기
nft add rule ip filter output ip daddr 192.168.0.0/24 accept
```

##### inet 테이블에서 규칙 삭제

```
# nft -a list ruleset
table inet filter {
        chain input {
                type filter hook input priority 0; policy accept;
                ct state established,related accept # handle 4
                ip saddr 10.1.1.1 tcp dport ssh accept # handle 5
          ...
# 핸들이 5인 규칙 삭제하기
# nft delete rule inet filter input handle 5
```

## 집합

nftables에는 두 가지 집합 개념이 있다. 익명 집합은 따로 이름이 없는 집합이다. 집합을 쓰는 규칙을 만들 때 집합 멤버들을 중괄호로 감싸고 쉼표로 원소들을 구분한다. 그 규칙이 제거되면 집합도 제거된다. 이 집합은 갱신이 불가능하다. 즉 익명 집합은 일단 선언하고 나면 그 익명 집합을 쓰는 규칙을 제거/변경하지 않고는 변경할 수 없다.

##### 익명 집합 이용해 특정 서브넷 및 포트 허용하기

```
nft add rule filter input ip saddr { 10.0.0.0/8, 192.168.0.0/16 } tcp dport { 22, 443 } accept
```

기명 집합은 규칙에서 참조하기 전에 먼저 정의해야 한다. 익명 집합과 달리 언제든 기명 집합의 원소를 추가하거나 제거할 수 있다. 규칙에서 집합 이름 앞에 @를 붙여서 집합을 참조한다.

##### 기명 집합 이용해 주소 및 포트 허용하기

```
nft add rule filter input ip saddr @allowed_hosts tcp dport @allowed_ports accept
```

집합 allowed_hosts와 allowed_ports가 먼저 만들어져 있어야 한다. 다음 절에서 nft set 문법을 더 자세히 설명한다.

<pre>
<strong>add set</strong> [<em>family</em>] <em>table set</em> <strong>{ type</strong> <em>type</em> <strong>;</strong> [<strong>flags</strong> <em>flags</em> <strong>;</strong>] [<strong>timeout</strong> <em>timeout</em> <strong>;</strong>] [<strong>gc-interval</strong> <em>gc-interval</em> <strong>;</strong>] [<strong>elements = {</strong> <em>element</em>[<strong>,</strong> ...] <strong>} ;</strong>] [<strong>size</strong> <em>size</em> <strong>;</strong>] [<strong>policy</strong> <em>policy</em> <strong>;</strong>] [<strong>auto-merge ;</strong>] <strong>}</strong>
{<strong>delete</strong> | <strong>list</strong> | <strong>flush</strong>} <strong>set</strong> [<em>family</em>] <em>table set</em>
<strong>list sets</strong> [<em>family</em>]
<strong>delete set</strong> [<em>family</em>] <em>table</em> <strong>handle</strong> <em>handle</em>
{<strong>add</strong> | <strong>delete</strong>} <strong>element</strong> [<em>family</em>] <em>table set</em> <strong>{</strong> <em>element</em>[<strong>,</strong> ...] <strong>}</strong>
</pre>

집합은 사용자 정의 데이터 타입인 원소 컨테이너다. 사용자 지정 이름으로 유일하게 식별되며 테이블에 붙는다. 집합 생성 시점에 지정할 수 있는 플래그들로 동작을 조정할 수 있다.

<dl>
<dt><code>add</code></dt>
<dd>지정한 테이블에 새 집합 추가. 집합 속성을 지정하는 방법에 대해선 아래의 집합 지정 표 참고.</dd>
<dt><code>delete</code></dt>
<dd>지정한 집합 삭제.</dd>
<dt><code>list</code></dt>
<dd>지정한 집합의 원소 표시.</dd>
<dt><code>flush</code></dt>
<dd>지정한 집합의 모든 원소 제거.</dd>
<dt><code>add element</code></dt>
<dd>지정한 집합에 쉽표 구분 목록의 원소들을 추가.</dd>
<dt><code>delete element</code></dt>
<dd>지정한 집합에서 쉼표 구분 목록의 원소들을 삭제.</dd>
</dl>

표 8: 집합 지정

| 키워드             | 설명 | 타입 |
| ------------------ | ---- | ---- |
| type               | 집합 원소의 데이터 타입 | 문자열: ipv4_addr, ipv6_addr, ether_addr, inet_proto, inet_service, mark |
| flags              | 집합 플래그 | 문자열: constant, dynamic, interval, timeout |
| timeout            | 집합에서 원소가 유지되는 시간. 집합이 패킷 경로(룰셋)로부터 추가되는 경우 필수. | 문자열, 십진수에 단위 붙음. 단위: d, h, m, s |
| gc&#x2011;interval | 가비지 컬렉션 간격. timeout이나 timeout 플래그가 활성일 때만 사용 가능. | 문자열, 십진수에 단위 붙음. 단위: d, h, m, s |
| elements           | 집합에 담기는 원소들 | 집합 데이터 타입 |
| size               | 집합의 최대 원소 수. 집합이 패킷 경로(룰셋)로부터 추가되는 경우 필수. | 부호 없는 정수 (64비트) |
| policy             | 집합 정책 | 문자열: performance [기본], memory |
| auto&#x2011;merge  | 인접/중첩 집합 원소 자동 병합 (interval 집합에만) | |

## 맵

<pre>
<strong>add map</strong> [<em>family</em>] <em>table map</em> <strong>{ type</strong> <em>type</em> [<strong>flags</strong> <em>flags</em> <strong>;</strong>] [<strong>elements = {</strong> <em>element</em>[<strong>,</strong> ...] <strong>} ;</strong>] [<strong>size</strong> <em>size</em> <strong>;</strong>] [<strong>policy</strong> <em>policy</em> <strong>;</strong>] <strong>}</strong>
{<strong>delete</strong> | <strong>list</strong> | <strong>flush</strong>} <strong>map</strong> [<em>family</em>] <em>table map</em>
<strong>list maps</strong> [<em>family</em>]
{<strong>add</strong> | <strong>delete</strong>} <strong>element</strong> [<em>family</em>] <em>table map</em> <strong>{ elements = {</strong> <em>element</em>[<strong>,</strong> ...] <strong>} ; }</strong>
</pre>

맵은 입력으로 하는 어떤 특정 키에 따라 데이터를 저장한다. 사용자 지정 이름으로 유일하게 식별되며 테이블에 붙는다.

<dl>
<dt><code>add</code></dt>
<dd>지정한 테이블에 새 맵 추가.</dd>
<dt><code>delete</code></dt>
<dd>지정한 맵 삭제.</dd>
<dt><code>list</code></dt>
<dd>지정한 맵의 원소 표시.</dd>
<dt><code>flush</code></dt>
<dd>지정한 맵의 모든 원소 제거.</dd>
<dt><code>add element</code></dt>
<dd>지정한 맵에 쉼표 구분 목록의 원소들을 추가.</dd>
<dt><code>delete element</code></dt>
<dd>지정한 맵에서 쉼표 구분 목록의 원소들을 삭제.</dd>
</dl>

표 9: 맵 지정

| 키워드   | 설명 | 타입 |
| -------- | ---- | ---- |
| type     | 맵 원소의 데이터 타입 | 문자열 ':' 문자열: ipv4_addr, ipv6_addr, ether_addr, inet_proto, inet_service, mark, counter, quota. counter과 quota는 키로 쓸 수 없음 |
| flags    | 맵 플래그 | 문자열: constant, interval |
| elements | 맵에 담기는 원소들 | 맵 데이터 타입 |
| size     | 맵의 최대 원소 수 | 부호 없는 정수 (64비트) |
| policy   | 맵 정책 | 문자열: performance [기본], memory |

## 플로테이블

<pre>
{<strong>add</strong> | <strong>create</strong>} <strong>flowtable</strong> [<em>family</em>] <em>table flowtable</em> <strong>{ hook</strong> <em>hook</em> <strong>priority</strong> <em>priority</em> <strong>; devices = {</strong> <em>device</em>[<strong>,</strong> ...] <strong>} ; }</strong>
<strong>list flowtables</strong> [<em>family</em>]
{<strong>delete</strong> | <strong>list</strong>} <strong>flowtable</strong> {<em>family</em>] <em>table flowtable</em>
<strong>delete flowtable</strong> [<em>family</em>] <em>table</em> <strong>handle</strong> <em>handle</em>
</pre>

플로테이블을 통해 소프트웨어에서 패킷 포워딩 속도를 높일 수 있다. 입력 인터페이스, 출발 및 목적 주소, 출발 및 목적 포트, 제3/4계층 프로토콜로 이뤄진 튜플을 통해 플로테이블 항목을 나타낸다. 각 항목에는 또한 패킷을 포워딩 하기 위한 목적 인터페이스와 (링크 계층 목적 주소를 갱신하기 위한) 게이트웨이 주소를 캐싱 한다. ttl 및 hoplimit 필드도 줄어든다. 그래서 플로테이블은 패킷이 전통적 포워딩 경로를 우회할 수 있는 또 다른 경로를 제공한다. 플로테이블은 prerouting 훅 전에 있는 ingress 훅에 위치한다. forward 체인에서 flow 식을 통해 오프로드 하고 싶은 흐름을 선택할 수 있다. 플로테이블은 주소 패밀리와 이름으로 식별된다. 주소 패밀리는 `ip`, `ip6`, `inet` 중 하나여야 한다. `inet` 주소 패밀리는 하이브리드 IPv4/IPv6 테이블을 만드는 데 쓰는 가상의 패밀리다. 패밀리를 지정하지 않으면 기본으로 `ip`를 쓴다.

`priority`는 부호 있는 정수나 (0을 나타내는) `filter`일 수 있다. 더하기와 빼기를 써서 상대 우선순위를 지정할 수 있다. 가령 `filter + 5`는 `5`를 나타낸다.

<dl>
<dt><code>add</code></dt>
<dd>지정한 패밀리에 지정한 이름으로 새 플로테이블 추가.</dd>
<dt><code>delete</code></dt>
<dd>지정한 플로테이블 삭제.</dd>
<dt><code>list</code></dt>
<dd>모든 플로테이블 나열.</dd>
</dl>

## 상태 객체

<pre>
{<strong>add</strong> | <strong>delete</strong> | <strong>list</strong> | <strong>reset</strong>} <em>type</em> [<em>family</em>] <em>table object</em>
<strong>delete</strong> <em>type</em> [<em>family</em>] <em>table</em> <strong>handle</strong> <em>handle</em>
<strong>list counters</strong> [<em>family</em>]
<strong>list quotas</strong> [<em>family</em>]
</pre>

상태 객체는 테이블에 붙으며 유일한 이름으로 식별된다. 규칙들에서 상태 정보를 모은 것이며 규칙에서 참조하려면 "타입 이름" 키워드를 쓴다. 가령 "counter 이름"으로 쓴다.

<dl>
<dt><code>add</code></dt>
<dd>지정한 테이블에 새 상태 객체 추가.</dd>
<dt><code>delete</code></dt>
<dd>지정한 객체 삭제.</dd>
<dt><code>list</code></dt>
<dd>객체가 담은 상태 정보 표시.</dd>
<dt><code>reset</code></dt>
<dd>상태 객체 나열 및 재설정.</dd>
</dl>

### ct helper

<pre>
<strong>ct helper</strong> <em>helper</em> <strong>{ type</strong> <em>type</em> <strong>protocol</strong> <em>protocol</em> <strong>;</strong> [<strong>l3proto</strong> <em>family</em> <strong>;</strong>] <strong>}</strong>
</pre>

ct helper로 연결 추적 헬퍼를 정의하며, 그걸 `ct helper set` 문으로 사용할 수 있다. `type`과 `protocol`은 필수고 l3proto는 지정하지 않으면 테이블 패밀리로 정한다. 즉 inet 테이블에서는 커널에서 지원하면 ipv4 및 ipv6 헬퍼 백엔드를 모두 적재하려고 시도하게 된다.

표 10: conntrack 헬퍼 지정

| 키워드   | 설명 | 타입 |
| -------- | ---- | ---- |
| type     | 헬퍼 타입 이름 | 따옴표 친 문자열 (예: "ftp") |
| protocol | 헬퍼의 제4계층 프로토콜 | 문자열 (예: tcp) |
| l3proto  | 헬퍼의 제3계층 프로토콜 | 주소 패밀리 (예: ip) |

##### ftp 헬퍼 정의하고 할당하기

iptables와 달리 conntrack 검색이 완료된 후에, 예를 들어 기본 훅 우선순위 0으로 헬퍼 할당을 수행해야 한다.

```
table inet myhelpers {
    ct helper ftp-standard {
        type "ftp" protocol tcp
    }
    chain prerouting {
        type filter hook prerouting priority 0;
        tcp dport 21 ct helper set "ftp-standard"
    }
}
```

### ct timeout

<pre>
<strong>ct timeout</strong> <em>name</em> <strong>{ protocol</strong> <em>protocol</em> <strong>; policy = {</strong> <em>state</em><strong>:</strong> <em>value</em> [<strong>,</strong> ...] <strong>} ;</strong> [<strong>l3proto</strong> <em>family</em> <strong>;</strong>] <strong>}</strong>
</pre>

ct timeout으로 연결 추적 타임아웃 값을 변경한다. `ct timeout set` 문으로 타임아웃 정책을 할당한다. `protocol`과 `policy`는 필수고 l3proto는 지정하지 않으면 테이블 패밀리로 정한다.

표 11: conntrack 타임아웃 지정

| 키워드   | 설명 | 타입 |
| -------- | ---- | ---- |
| protocol | 타임아웃 객체의 제4계층 프로토콜 | 문자열 (예: tcp) |
| state    | 연결 상태 이름 | 문자열 (예: "established") |
| value    | 연결 상태의 타임아웃 값 | 부호 없는 정수 |
| l3proto  | 타임아웃 객체의 제3계층 프로토콜 | 주소 패밀리 (예: ip) |

##### ct 타임아웃 정책 정의하고 할당하기

```
table ip filter {
        ct timeout customtimeout {
                protocol tcp;
                l3proto ip
                policy = { established: 120, close: 20 }
        }

        chain output {
                type filter hook output priority filter; policy accept;
                ct timeout set "customtimeout"
        }
}
```

##### 갱신된 타임아웃 정책 확인하기

```
% conntrack -E
```

다음처럼 나와야 한다.

```
[UPDATE] tcp      6 120 ESTABLISHED src=172.16.19.128 dst=172.16.19.1
sport=22 dport=41360 [UNREPLIED] src=172.16.19.1 dst=172.16.19.128
sport=41360 dport=22
```

### ct expectation

<pre>
<strong>ct expectation</strong> <em>name</em> <strong>{ protocol</strong> <em>protocol</em> <strong>; dport</strong> <em>dport</em> <strong>; timeout</strong> <em>timeout</em> <strong>; size</strong> <em>size</em> <strong>;</strong> [<strong>l3proto</strong> <em>family</em> <strong>;</strong>] <strong>}</strong>
</pre>

ct expectation으로 연결 예상을 만든다. `ct expectation set` 문으로 예상을 할당한다. `protocol`, `dport`, `timeout`, `size`는 필수고 l3proto는 지정하지 않으면 테이블 패밀리로 정한다.

표 12: 연결 예상 지정

| 키워드   | 설명 | 타입 |
| -------- | ---- | ---- |
| protocol | 예상 객체의 제4계층 프로토콜 | 문자열 (예: tcp) |
| dport    | 예상 연결의 목적 포트 | 부호 없는 정수 |
| timeout  | 예상의 타임아웃 값 | 부호 없는 정수 |
| size     | 예상의 크기 값 | 부호 없는 정수 |
| l3proto  | 예상 객체의 제3계층 프로토콜 | 주소 패밀리 (예: ip) |

##### ct 예상 정책 정의하고 할당하기

```
table ip filter {
        ct expectation expect {
                protocol udp
                dport 9876
                timeout 2m
                size 8
                l3proto ip
        }

        chain input {
                type filter hook input priority filter; policy accept;
                ct expectation set "expect"
        }
}
```

### counter

<pre>
<strong>counter</strong> [<em>packets bytes</em>]
</pre>

표 13: 카운터 지정

| 키워드  | 설명 | 타입 |
| ------- | ---- | ---- |
| packets | 시작 패킷 카운트 | 부호 없는 정수 (64비트) |
| bytes   | 시작 바이트 카운트 | 부호 없는 정수 (64비트) |

### quota

<pre>
<strong>quota</strong> [<strong>over</strong> | <strong>until</strong>] [<em>used</em>]
</pre>

표 14: 쿼터 지정

| 키워드 | 설명 | 타입 |
| ------ | ---- | ---- |
| quota  | 쿼터 제한, 쿼터 이름으로 사용 | 인자 둘. 부호 없는 정수(64비트)와 문자열: bytes, kbytes, mbytes. 그 인자 앞에 "over"와 "until"이 옴. |
| used   | 쿼터의 시작 값 | 인자 둘. 부호 없는 정수(64비트)와 문자열: bytes, kbytes, mbytes |

## 식

식은 값을 나타내는데, 네트워크 주소나 포트 번호 같은 상수일 수도 있고 룰셋을 평가하면서 패킷에서 수집한 데이터일 수도 있다. 이진식, 논리식, 관계식 등으로 식들을 결합해서 (검사를 위한) 복합식 내지 관계식을 만들 수 있다. NAT나 패킷 마킹 같은 특정 동작에 인자로 쓰기도 한다.

각 식에는 데이터 타입이 있고, 그에 따라 크기, 심볼 값의 파싱 및 표현 방법, 다른 식과의 타입 호환성이 결정된다.

### describe 명령

<pre>
<strong>describe</strong> <em>expression</em> | <em>data type</em>
</pre>

`describe` 명령은 식의 종류와 그 데이터 타입에 대한 정보를 보여 준다. 데이터 타입을 줄 수도 있으며, 그 경우 nft는 그 타입에 대한 추가 정보를 표시한다.

##### describe 명령

```
$ nft describe tcp flags
payload expression, datatype tcp_flag (TCP flag) (basetype bitmask, integer), 8 bits

predefined symbolic constants:
fin                           0x01
syn                           0x02
rst                           0x04
psh                           0x08
ack                           0x10
urg                           0x20
ecn                           0x40
cwr                           0x80
```

## 데이터 타입

데이터 타입에 따라 크기, 심볼 값의 파싱 및 표현 방법, 식의 타입 호환성이 결정된다. 여러 가지 전역 데이터 타입이 있으며, 추가로 어떤 식들에서 그 식 종류에 한정된 데이터 타입을 추가로 정의한다. 대부분의 데이터 타입은 크기가 고정돼 있지만 일부는 크기가 동적일 수 있는데, 가령 문자열 타입이 그렇다.

어떤 타입에는 미리 정의된 심볼 상수들이 있다. nft `describe` 명령으로 그 상수들을 나열할 수 있다.

```
$ nft describe ct_state
datatype ct_state (conntrack state) (basetype bitmask, integer), 32 bits

pre-defined symbolic constants (in hexadecimal):
invalid                         0x00000001
new ...
```

하위 타입에서 다른 타입이 파생될 수도 있다. 예를 들어 IPv4 주소 타입은 정수 타입에서 파생된 것인데, IPv4 주소를 정수 값으로도 나타낼 수 있다는 뜻이다.

특정 맥락(집합 및 맵 정의)에서는 데이터 타입을 명시적으로 지정해야 한다. 타입마다 있는 이름을 거기 쓴다.

### 정수 타입

| 이름 | 키워드  | 크기 | 기반 타입 |
| ---- | ------- | ---- | --------- |
| 정수 | integer | 가변 | -         |

정수 타입은 수 값에 쓴다. 10진수, 16진수, 8진수로 나타낼 수 있다. 정수 타입에는 정해진 크기가 없으며 쓰이는 식에 따라 그 크기가 결정된다.

### 비트마스크 타입

| 이름       | 키워드  | 크기 | 기반 타입 |
| ---------- | ------- | ---- | --------- |
| 비트마스크 | bitmask | 가변 | integer   |

비트마스크 타입(`bitmask`)은 비트마스크에 쓴다.

### 문자열 타입

| 이름   | 키워드 | 크기 | 기반 타입 |
| ------ | ------ | ---- | --------- |
| 문자열 | string | 가변 | -         |

문자열 타입은 문자열에 쓴다. 문자열은 알파벳 문자(a-zA-Z)로 시작하고 0개 이상의 알파벳이나 숫자, /, -, \_, . 문자가 온다. 추가로 큰괄호(")로 감싼 건 뭐든 문자열로 인식한다.

##### 문자열 표시

```
# 인터페이스 이름
filter input iifname eth0

# 기이한 인터페이스 이름
filter input iifname "(eth0)"
```

### 링크 계층 주소 타입

| 이름           | 키워드 | 크기 | 기반 타입 |
| -------------- | ------ | ---- | --------- |
| 링크 계층 주소 | lladdr | 가변 | integer   |

링크 계층 주소 타입은 링크 계층 주소에 쓴다. 링크 계층 주소는 가변 개수의 16진수 숫자 두개 묶음을 콜론(:)으로 구분해서 나타낸다.

##### 링크 계층 주소 표시

```
# 이더넷 목적 MAC 주소
filter input ether daddr 20:c9:d0:43:12:d9
```

### IPv4 주소 타입

| 이름      | 키워드    | 크기   | 기반 타입 |
| --------- | --------- | ------ | --------- |
| IPv4 주소 | ipv4_addr | 32비트 | integer   |

IPv4 주소 타입은 IPv4 주소에 쓴다. 점 찍은 10진수, 점 찍은 16진수, 점 찍은 8진수, 10진수, 16진수, 8진수 표기, 또는 호스트 이름으로 주소를 나타낸다. 호스트 이름은 표준 시스템 리졸버를 이용해 해석한다.

##### IPv4 주소 표시

```
# 점 찍은 10진수 표기
filter output ip daddr 127.0.0.1

# 호스트 이름
filter output ip daddr localhost
```

### IPv6 주소 타입

| 이름      | 키워드    | 크기    | 기반 타입 |
| --------- | --------- | ------- | --------- |
| IPv6 주소 | ipv6_addr | 128비트 | integer   |

IPv6 주소 타입은 IPv6 주소에 쓴다. 호스트 이름이나 콜론으로 구분된 16진수 하프워드들로 나타낸다. 포트 번호와 구별하기 위해 주소를 대괄호("[]")로 감쌀 수도 있다.

##### IPv6 주소 표시

```
# 축약된 루프백 주소
filter output ip6 daddr ::1
```

##### 대괄호 표기법을 쓴 IPv6 주소 표시

```
# []가 없으면 포트 번호(22)가 ipv6 주소의 일부인 것으로
# 파싱 됨
ip6 nat prerouting tcp dport 2222 dnat to [1ce::d0]:22
```

### 불리언 타입

| 이름   | 키워드  | 크기  | 기반 타입 |
| ------ | ------- | ----- | --------- |
| 불리언 | boolean | 1비트 | integer   |

불리언 타입은 편의를 위한 사용자 공간의 문법적 타입이다. (보통 암묵적인) 관계 식의 오른쪽에 쓰여서 왼쪽 식을 불리언 (일반적으로 존재 여부) 검사로 바꾼다.

표 15: 다음 키워드들은 자동으로 해당 값의 불리언 타입으로 결정된다.

| 키워드  | 값 |
| ------- | -- |
| exists  | 1  |
| missing | 0  |

표 16: 불리언 비교를 지원하는 식들

| 식         | 동작 |
| ---------- | ---- |
| fib        | 라우트 존재 확인. |
| exthdr     | IPv6 확장 헤더 존재 확인. |
| tcp option | TCP 옵션 헤더 존재 확인. |

##### 불리언 지정

```
# 라우트 존재하면 일치
filter input fib daddr . iif oif exists

# IPv6 트래픽 중 단편화 안 된 패킷에 일치
filter input exthdr frag missing

# TCP 타임스탬프 옵션이 있으면 일치
filter input tcp option timestamp exists
```

### ICMP 타입 타입

| 이름      | 키워드    | 크기  | 기반 타입 |
| --------- | --------- | ----- | --------- |
| ICMP 타입 | icmp_type | 8비트 | integer   |

ICMP 타입 타입은 ICMP 헤더의 type 필드를 간편하게 지정하는 데 쓴다.

표 17: ICMP 타입 지정 시 사용할 수 있는 키워드

| 키워드                  | 값 |
| ----------------------- | -- |
| echo-reply              | 0  |
| destination-unreachable | 3  |
| source-quench           | 4  |
| redirect                | 5  |
| echo-request            | 8  |
| router-advertisement    | 9  |
| router-solicitation     | 10 |
| time-exceeded           | 11 |
| parameter-problem       | 12 |
| timestamp-request       | 13 |
| timestamp-reply         | 14 |
| info-request            | 15 |
| info-reply              | 16 |
| address-mask-request    | 17 |
| address-mask-reply      | 18 |

##### ICMP 타입 지정

```
# 핑 패킷 일치
filter output icmp type { echo-request, echo-reply }
```

### ICMP 코드 타입

| 이름      | 키워드    | 크기  | 기반 타입 |
| --------- | --------- | ----- | --------- |
| ICMP 코드 | icmp_code | 8비트 | integer   |

ICMP 코드 타입은 ICMP 헤더의 code 필드를 간편하게 지정하는 데 쓴다.

표 18: ICMP 코드 지정 시 사용할 수 있는 키워드

| 키워드           | 값 |
| ---------------- | -- |
| net-unreachable  | 0  |
| host-unreachable | 1  |
| prot-unreachable | 2  |
| port-unreachable | 3  |
| net-prohibited   | 9  |
| host-prohibited  | 10 |
| admin-prohibited | 13 |

### ICMPv6 타입 타입

| 이름        | 키워드      | 크기  | 기반 타입 |
| ----------- | ----------- | ----- | --------- |
| ICMPv6 타입 | icmpv6_type | 8비트 | integer   |

ICMPv6 타입 타입은 ICMPv6 헤더의 type 필드를 간편하게 지정하는 데 쓴다.

표 19: ICMPv6 타입 지정 시 사용할 수 있는 키워드

| 키워드                  | 값  |
| ----------------------- | --- |
| destination-unreachable | 1   |
| packet-too-big          | 2   |
| time-exceeded           | 3   |
| parameter-problem       | 4   |
| echo-request            | 128 |
| echo-reply              | 129 |
| mld-listener-query      | 130 |
| mld-listener-report     | 131 |
| mld-listener-done       | 132 |
| mld-listener-reduction  | 132 |
| nd-router-solicit       | 133 |
| nd-router-advert        | 134 |
| nd-neighbor-solicit     | 135 |
| nd-neighbor-advert      | 136 |
| nd-redirect             | 137 |
| router-renumbering      | 138 |
| ind-neighbor-solicit    | 141 |
| ind-neighbor-advert     | 142 |
| mld2-listener-report    | 143 |

##### ICMPv6 타입 지정

```
# ICMPv6 핑 패킷 일치
filter output icmpv6 type { echo-request, echo-reply }
```

### ICMPv6 코드 타입

| 이름        | 키워드      | 크기  | 기반 타입 |
| ----------- | ----------- | ----- | --------- |
| ICMPv6 코드 | icmpv6_code | 8비트 | integer   |

ICMPv6 코드 타입은 ICMPv6 헤더의 code 필드를 간편하게 지정하는 데 쓴다.

표 20: ICMPv6 코드 지정 시 사용할 수 있는 키워드

| 키워드           | 값 |
| ---------------- | -- |
| no-route         | 0  |
| admin-prohibited | 1  |
| addr-unreachable | 3  |
| port-unreachable | 4  |
| policy-fail      | 5  |
| reject-route     | 6  |

### ICMPvX 코드 타입

| 이름        | 키워드      | 크기  | 기반 타입 |
| ----------- | ----------- | ----- | --------- |
| ICMPvX 코드 | icmpv6_type | 8비트 | integer   |

ICMPvX 코드 타입은 ICMP와 ICMPv6의 코드 타입에서 겹치는 값들을 추출한 것이며 inet 패밀리에서 쓰기 위한 것이다.

표 21: ICMPvX 코드 지정 시 사용할 수 있는 키워드

| 키워드           | 값 |
| ---------------- | -- |
| no-route         | 0  |
| port-unreachable | 1  |
| host-unreachable | 2  |
| admin-prohibited | 3  |

### conntrack 타입

표 22: ct 식과 문에 쓰는 타입들

| 이름                 | 키워드    | 크기    | 기반 타입 |
| -------------------- | --------- | ------- | --------- |
| conntrack state      | ct_state  | 4바이트 | bitmask   |
| conntrack direction  | ct_dir    | 8비트   | integer   |
| conntrack status     | ct_status | 4바이트 | bitmask   |
| conntrack event bits | ct_event  | 4바이트 | bitmask   |
| conntrack label      | ct_label  | 128비트 | bitmask   |

위의 타입들 각각에 대해 편의를 위한 키워드들이 있다.

표 23: conntrack state (ct_state)

| 키워드      | 값 |
| ----------- | -- |
| invalid     | 1  |
| established | 2  |
| related     | 4  |
| new         | 8  |
| untracked   | 64 |

표 24: conntrack direction (ct_dir)

| 키워드   | 값 |
| -------- | -- |
| original | 0  |
| reply    | 1  |

표 25: conntrack status (ct_status)

| 키워드     | 값  |
| ---------- | --- |
| expected   | 1   |
| seen-reply | 2   |
| assured    | 4   |
| confirmed  | 8   |
| snat       | 16  |
| dnat       | 32  |
| dying      | 512 |

표 26: conntrack event bits (ct_event)

| 키워드    | 값   |
| --------- | ---- |
| new       | 1    |
| related   | 2    |
| destroy   | 4    |
| reply     | 8    |
| assured   | 16   |
| protoinfo | 32   |
| helper    | 64   |
| mark      | 128  |
| seqadj    | 256  |
| secmark   | 512  |
| label     | 1024 |

conntrack label 타입(ct_label)에 가능한 키워드들은 런타임에 `/etc/connlabel.conf`에서 읽어 들인다.

## 기본 식

### meta 식

### socket 식

### osf 식

### fib 식

### 라우팅 식

### ipsec 식

## 페이로드 식

### 이더넷 헤더 식

### VLAN 헤더 식

### ARP 헤더 식

### IPv4 헤더 식

### ICMP 헤더 식

### IGMP 헤더 식

### IPv6 헤더 식

### ICMPv6 헤더 식

### TCP 헤더 식

### UDP 헤더 식

### UDP-Lite 헤더 식

### SCTP 헤더 식

### DCCP 헤더 식

### 인증 헤더 식

### 보안 페이로드 캡슐화 헤더 식

### IPCOMP 헤더 식

### 무가공 페이로드 식

### 확장 헤더 식

### conntrack 식

## 문

### 판정 문

### 페이로드 문

### 확장 헤더 문

### 로그 문

### 거절 문

### 카운터 문

### conntrack 문

### meta 문

### 제한 문

### NAT 문

### TPROXY 문

### SYNPROXY 문

### flow 문

### queue 문

### dup 문

### fwd 문

### set 문

### map 문

### vmap 문

## 추가 명령

### monitor

## 오류 보고

## 종료 상태

## SEE ALSO

`libnftables(3)`, `libnftables-json(5)`, `iptables(8)`, `ip6tables(8)`, `arptables(8)`, `ebtables(8)`, `ip(8)`, `tc(8)`

공식 위키: https://wiki.nftables.org

## AUTHORS

Patrick McHardy와 Pablo Neira Ayuso가 Netfilter 커뮤니티의 여러 다른 공헌자들과 함께 nftables를 작성했다.

## COPYRIGHT

Copyright © 2008-2014 Patrick McHardy <kaber@trash.net> Copyright © 2013-2018 Pablo Neira Ayuso <pablo@netfilter.org>

nftables is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License version 2 as published by the Free Software Foundation.

This documentation is licensed under the terms of the Creative Commons Attribution-ShareAlike 4.0 license, CC BY-SA 4.0 http://creativecommons.org/licenses/by-sa/4.0/.

----

12/06/2019 a8347553
