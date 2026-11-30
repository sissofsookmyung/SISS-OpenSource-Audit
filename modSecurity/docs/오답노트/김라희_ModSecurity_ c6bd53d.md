### 개요

- **분석 대상** : **ModSecurity** https://github.com/owasp-modsecurity/ModSecurity
- **커밋 해시** : c6bd53d

### 발견된 보안 문제



- 취약점
Multipart 파일 업로드에서 filename*를 제대로 처리하지 못해 WAF 검사를 우회할 가능성 존재

-> 기존 ModSecurity는 `filename="파일명"` 형식만 처리할 수 있었으나, 파일 업로드 요청에서는 `filename*=UTF-8''파일명` 형식도 사용될 수 있음. 이 경우 ModSecurity가 `filename*` 파라미터를 인식하지 못해 실제 업로드되는 파일명과 WAF가 검사하는 파일명 간에 불일치가 발생할 수 있음. 이로 인해 악성 파일명이 포함된 업로드 요청이 WAF의 검사 과정에서 제대로 탐지되지 않을 가능성이 존재함.



### 해결 방법(변경 내역)

#### 해당 파일: apache2/msc_multipart.c

else if (strcmp(name, "filename*") == 0) {
    ...
    msr->mpd->mpp->filename_star = apr_pstrdup(msr->mp, value);
    msr->mpd->mpp->filename = apr_pstrdup(msr->mp, value);
}

기존에는 filename=만 제대로 처리했지만, 이제 filename*=도 파싱하도록 변경

filename*=charset'language'filename

다음 형식을 파싱하고 유효성을 검사하도록 추가

if (*p == '%') {
    if ((*(p+1) == '\0') ||
        (!isxdigit(*(p+1))) ||
        (!isxdigit(*(p+2)))) {
        return -18;
    }
    p += 3;
}

특히 잘못된 퍼센트 인코딩을 검사

#### 해당 파일: apache2/re_variables.c

return var_simple_generate(
    var, vartab, mptmp, msr->multipart_filename
);

기존 단일 변수로 파일명을 가져오던 것을

for (i = 0; i < msr->mpd->parts->nelts; i++) {
    ...
    rvar->value = parts[i]->filename;
    ...
}

multipart 파트들을 순회하면서 각각의 파일명을 가져오도록 바꿈





### 변경 요약
| 구분 | 기존 로직 | 수정 로직 | 보안적 의미 |
|---|---|---|---|
| `filename*` 처리 | Multipart 헤더에서 `filename="파일명"` 형식만 처리 | `filename*=charset'language'파일명` 형식도 파싱하도록 추가 | `filename*`를 이용한 파일명 검사 우회 방지 |
| 파일명 우선순위 | `filename`을 파일명으로 사용 | `filename`과 `filename*`가 함께 있으면 `filename*`를 우선 적용 | WAF와 실제 요청 처리 측의 파일명 해석 차이로 인한 검사 우회 방지 |
| 파일명 형식 검증 | `filename*`의 형식과 인코딩을 별도로 검증하지 않음 | charset, 구분자, 퍼센트 인코딩의 유효성을 검사 | 잘못된 파일명 형식을 이용한 파서 혼란 및 우회 방지 |
| 파일명 검사 변수 | `MULTIPART_FILENAME`이 단일 파일명만 참조 | Multipart 각 파트를 순회해 파일별 파일명을 제공하도록 변경 | 여러 파일을 업로드할 때 특정 파일의 보안 검사 누락 방지 |
| 파일명 부가 정보 | 파일명 charset 및 language 정보 미제공 | `MULTIPART_FILENAME_CHARSET`, `MULTIPART_FILENAME_LANGUAGE` 변수 추가 | 파일명 인코딩 및 언어 정보를 별도로 검사 가능 |
| 중복 헤더 탐지 | 중복 헤더 탐지 결과를 통합된 변수로 제공하지 않음 | `MULTIPART_DUPLICATE_PART_HEADER` 변수 추가 및 엄격 모드 오류 처리에 반영 | 중복 헤더를 이용한 파서 해석 차이 및 보안 검사 우회 방지 |

### 결론

Multipart 파일명의 다양한 인코딩과 중복 헤더를 악용해gi WAF의 파일명 검사를 우회하는 것을 방지하고, 업로드 파일에 대한 보안 검사 신뢰성을 강화하기 위한 패치에 해당

### 참고 자료

- 릴리즈 노트 : [Release v3.0.17 · ModSecurity](https://github.com/owasp-modsecurity/ModSecurity/releases?utm_source=chatgpt.com)