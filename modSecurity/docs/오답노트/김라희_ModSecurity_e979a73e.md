### 개요

- **분석 대상** : **ModSecurity** https://github.com/owasp-modsecurity/ModSecurity
- **커밋 해시** : e979a73e

### 발견된 보안 문제

- 취약점
XML 요청 본문 처리 기능에서 초기화되지 않은 포인터 역참조(Uninitialized Pointer Dereference)가능

-> 공격자가 조작한 HTTP 요청을 통해 서버 프로세스의 메모리에 잘못된 쓰기 작업을 유발할 가능성 존재



### 해결 방법(변경 내역)

#### 해당 파일: src/request_body_processor/xml.cc

① XMLNodes 생성자 수정

수정 전 :
```XMLNodes::XMLNodes(Transaction *transaction)
    : currpath(""),
    currval(""),
    currval_is_set(false),
    m_transaction(transaction)
    {}```

수정 후 : 
```XMLNodes::XMLNodes(Transaction *transaction)
    : currpath(""),
    currval(""),
    currval_is_set(false),
    m_transaction(transaction),
    parsing_ctx_arg(NULL)
    {}```

기존 parsing_ctx_arg 포인터가 초기화되지 않던 문제를 생성자에서 NULL로 명시적으로 초기화시킴
-> 초기화되지 않은 포인터에 임의의 문자열이 들어가는 것 방지


② SAX 종료 태그 콜백 수정
수정 전: 
if (xml_data->m_transaction->addArgument(
        "XML",
        xml_data->currpath,
        xml_data->currval,
        0
    ) == false) {
    xmlStopParser(xml_data->parsing_ctx_arg);
}

수정 후:
if (xml_data->m_transaction->addArgument(
        "XML",
        xml_data->currpath,
        xml_data->currval,
        0
    ) == false
    && xml_data->parsing_ctx_arg != NULL) {
    xmlStopParser(xml_data->parsing_ctx_arg);
}

기존 addArgument()가 실패하면 포인터 유효성을 확인하지 않고 xmlStopParser()를 호출하던 것을 parsing_ctx_arg != NULL 조건을 추가함으로써 파서 컨텍스트가 유효하지 않을 때 xmlStopParser()가 호출되는 것을 방지했음

③ XML 파서 컨텍스트 연결 수정
수정 전:
// disable parser errors being printed to stderr
m_data.parsing_ctx_arg->options |=
    XML_PARSE_NOWARNING | XML_PARSE_NOERROR;

수정 후:
// disable parser errors being printed to stderr
m_data.parsing_ctx_arg->options |=
    XML_PARSE_NOWARNING | XML_PARSE_NOERROR;

// the SAX callback (onEndElement) stops parsing through this
// context when SecArgumentsLimit is hit; it must be set here,
// not only in the multi-chunk branch below.
m_data.xml_parser_state->parsing_ctx_arg =
    m_data.parsing_ctx_arg;

기존 SAX 콜백에서 사용하는 parsing_ctx_arg가 첫 번째 XML 청크 처리 경로에서는 제대로 연결되지 않았기에 첫 번째 XML 청크를 처리할 때도 파서 컨텍스트를 연결함으로써 SAX 콜백이 올바른 XML 파서 컨텍스트를 참조하도록 보장함





### 변경 요약
구분	기존 로직	수정 로직	보안적 의미
포인터 초기화	XMLNodes 생성자에서 parsing_ctx_arg를 초기화하지 않음	생성자에서 parsing_ctx_arg(NULL) 추가	초기화되지 않은 포인터 사용으로 발생하는 잘못된 메모리 접근 방지
파서 중단 처리	addArgument()가 실패하면 포인터 유효성 검사 없이 xmlStopParser() 호출	parsing_ctx_arg != NULL 조건을 추가한 후 파서 중단 함수 호출	유효하지 않은 파서 컨텍스트 참조로 인한 프로세스 충돌 방지
파서 컨텍스트 연결	첫 번째 XML 청크 처리 경로에서 SAX 콜백이 사용할 파서 컨텍스트가 연결되지 않음	m_data.xml_parser_state->parsing_ctx_arg에 실제 파서 컨텍스트 연결	XML 파싱 과정에서 잘못된 포인터를 참조하는 문제 방지
XML 인자 개수 제한	SecArgumentsLimit 초과 상황에서 파서 중단 처리 중 초기화되지 않은 포인터에 접근할 가능성 존재	포인터 초기화 및 유효성 검사 후 파서 중단 처리	XML 인자 개수 제한을 악용한 비정상 종료 및 서비스 거부 위험 완화
회귀 테스트	XML 인자 개수 제한 초과 상황에 대한 해당 테스트 케이스 없음	variable-XML.json에 XML 노드가 SecArgumentsLimit을 초과하는 테스트 추가	수정된 파서 처리 로직의 정상 동작과 비정상 종료 방지 여부 검증


### 결론
XML 파서의 초기화되지 않은 포인터 참조 문제를 해결하고 파서 컨텍스트의 유효성을 보장하여, 조작된 XML 요청을 통한 메모리 손상 및 서비스 거부(DoS) 위험을 방지하도록 수정한 보안 패치


### 참고 자료

- 관련 CVE 사이트 : [CVE-2026-73857](https://osv.dev/vulnerability/CVE-2026-73857?utm_source=chatgpt.com)
-> 인증되지 않은 원격 공격자가 조작된 HTTP 요청 하나로 취약점을 유발할 수 있음.
-> SecParseXmlIntoArgs가 On 또는 OnlyArgs로 설정된 경우에만 해당 취약점 경로에 도달할 수 있음.
-> 초기화되지 않은 XMLNodes::parsing_ctx_arg 포인터를 역참조하면서 공격자가 제어하는 주소에 상수값을 쓰는 메모리 손상이 발생할 수 있음.
-> 서비스 거부뿐 아니라 메모리 노출 및 실행 흐름 변조 가능성도 있음.

- 릴리즈 노트 : [Release v3.0.17 · ModSecurity](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v3.0.17?utm_source=chatgpt.com)