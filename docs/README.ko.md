<h1 align="center">JsonCSVBridge</h1>
<p align="center">
  <a href="https://github.com/hyunolike/json-csv-bridge">
    <img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fhyunolike%2Fjson-csv-bridge&count_bg=%23C83D3D&title_bg=%23555555&icon=github.svg&icon_color=%23E7E7E7&title=hits&edge_flat=false" height="18"/>
  </a>
  <a href="https://github.com/hyunolike/json-csv-bridge">
    <img src="https://jitpack.io/v/hyunolike/json-csv-bridge.svg" alt="jitpack" height="18">      
  </a>
  <a href="https://github.com/hyunolike/json-csv-bridge">
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT json-csv-bridge" height="18">
  </a>
  <br />
  <a href="https://github.com/hyunolike/json-csv-bridge">
    <img src="https://img.shields.io/badge/%EC%9D%B4%EB%84%88%EC%84%9C%ED%81%B4_1%EA%B8%B0-%EB%B0%B1%EC%97%94%ED%8A%B8%ED%8C%8C%ED%8A%B8_%EC%9E%A5%ED%98%84%ED%98%B8-ffcc8b" alt="이너서클 1기 백엔트파트 장현호" height="23">
  </a>
</p>

<p align="center">
  <a href="../README.md">English</a> ·
  <b>한국어</b> ·
  <a href="README.zh.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a>
</p>

> Inner Circle BE 1기 오픈소스 라이브러리 프로젝트 <br />
> 백엔트파트 장현호

JSON에 맞춰 자동으로 CSV파일을 생성해주는 라이브러리 입니다.

### 🧑🏼‍🎨오픈소스 사용 모범사례 흐름도
<img width="1044" alt="image" src="https://github.com/user-attachments/assets/f49bbe60-8b2d-4a31-bacb-5b48bb87ec99">

### 🧑🏼‍🌾개발 일지
- [[설계/최종본] 클래스다이어그램](https://github.com/hyunolike/json-csv-bridge/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D-05.-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8-%EC%B5%9C%EC%A2%85%EB%B3%B8)
- [[설계] 클래스다이어그램](https://github.com/hyunolike/json-csv-bridge/wiki/%EA%B0%9C%EB%B0%9C%EA%B8%B0%EB%A1%9D-03.-%08%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8-%EC%84%A4%EA%B3%84)

---
## Features (8)
- 기본. JSON 값 CSV 파일 변환 생성 🚀 `개발완료`
  - JSON 배열과 단일 JSON 객체를 모두 받습니다. CSV 열 순서는 입력 JSON의 키 순서를 그대로 따릅니다.
- 커스텀 CSV 필드 매핑 ⚠️ `개발 미완료`
  - 사용자가 JSON 필드를 CSV 열과 수동으로 매핑할 수 있도록 지원합니다. 예를 들어, JSON의 특정 필드를 CSV의 특정 열로 지정할 수 있습니다.
- 데이터 검증 및 정제 🚀 `개발완료`
  - 변환 전에 JSON 형식을 검증하고, 중첩 객체·배열·`null`을 CSV에 쓸 수 있는 형태로 정제합니다. 형식이 잘못되면 어느 위치가 문제인지 알려주는 `IllegalArgumentException`을 던집니다.
- CSV 포맷 설정 🚀 `개발완료`
  - `FormattingOptions`로 구분자, 인코딩, 행 구분자, 빈 값 표기, Excel용 BOM, 중첩 값의 열 펼치기를 지정할 수 있습니다.
- 데이터 필터링 및 선택적 변환 🚀 `개발완료`
  - `FilterCriteria`로 조건을 만족하는 레코드만 골라 변환합니다. (특정 필드만 선택해 내보내는 열 단위 필터링은 아직 지원하지 않습니다.)
- 병합 및 합치기 🚀 `개발완료`
  - 여러 JSON 문서를 하나의 CSV 파일로 병합합니다. 헤더는 모든 입력에 등장한 키의 합집합입니다.
- 변환 후 후처리 작업 ⚠️ `개발 미완료`
  - 변환 후 CSV 파일에 대해 추가적인 후처리 작업(예: 특정 열 삭제, 추가, 순서 변경)을 할 수 있는 기능을 제공합니다.
- CSV → JSON 역변환 🚀 `개발완료`
  - 반대 방향입니다. CSV를 다시 JSON으로 읽어들이며 숫자·불리언·`null`·중첩 값을 되살립니다.

## Dependencies
Depends on:
- Java 21
- Kotlin 1.9

런타임 의존성은 Jackson과 SLF4J API뿐입니다. **Spring을 쓰지 않는 프로젝트에서도 그대로 사용할 수 있습니다.**

## Include in your project
v2.2.0은 **JitPack**에서 사용할 수 있습니다. Maven Central 배포는 아직 완료되지 않았습니다. 아래에서 코어와 스타터 중 하나를 선택하세요. 스타터에는 코어가 포함됩니다.

```kotlin
repositories {
  mavenCentral()
  maven { url = uri("https://jitpack.io") }
}

dependencies {
  // 코어만 사용
  implementation("com.github.hyunolike.json-csv-bridge:json-csv-bridge:v2.2.0")

  // 또는 코어가 포함된 Spring Boot 스타터 사용
  // implementation("com.github.hyunolike.json-csv-bridge:json-csv-bridge-spring-boot-starter:v2.2.0")
}
```

저장소 단위 좌표 `com.github.hyunolike:json-csv-bridge`는 두 모듈을 함께 가져와 Spring Boot 스타터도 포함합니다. Spring 런타임 의존성 없이 사용하려면 위의 코어 모듈 좌표를 사용하세요.

<details>
<summary>Maven Central 좌표 — 배포 대기</summary>

아래 좌표는 Central 배포를 위해 설정한 값입니다. 두 아티팩트의 배포와 설치를 확인한 뒤 사용하세요. [배포 절차](../RELEASING.md)를 참고하세요.

```kotlin
repositories {
  mavenCentral()
}

dependencies {
  implementation("io.github.hyunolike:json-csv-bridge:2.2.0")
  // 또는 스타터
  // implementation("io.github.hyunolike:json-csv-bridge-spring-boot-starter:2.2.0")
}
```
</details>

## Usage
### 예제샘플 바로가기 ![](https://img.shields.io/badge/spring_boot-6DB33F?style=flat&logo=springboot&logoColor=white)
- 🚀[kotiln + spring boot](https://github.com/hyunolike/json-csv-bridge/blob/develop/examples/spring-boot-kotlin/src/main/kotlin/com/example/SpringBootKotlinApplication.kt)
- 🚀[java + spring boot](https://github.com/hyunolike/json-csv-bridge/blob/develop/examples/spring-boot-java/src/main/java/com/example/springbootjava/SpringBootJavaApplication.java)

```kotlin
import com.jsoncsvbridge.csv.FlattenMode
import com.jsoncsvbridge.csv.FormattingOptions
import com.jsoncsvbridge.factory.DefaultCsvCreatorFactory.Companion.generateCsv
import com.jsoncsvbridge.factory.DefaultCsvCreatorFactory.Companion.generateJson
import com.jsoncsvbridge.factory.DefaultCsvCreatorFactory.Companion.generateMergeCsv
import com.jsoncsvbridge.filter.Condition
import com.jsoncsvbridge.filter.FilterCriteria
import com.jsoncsvbridge.json.JsonToCsvCreator
```

### 1️⃣ 기본. JSON 값 CSV 파일 변환 생성
```kotlin
// 기능1. JSON 형식 문자열 CSV 파일로 변환
val jsonCreator = generateCsv("json")

val jsonInput = """
    [
        {"name": "Hyunho", "age": 30, "city": "New York"},
        {"name": "Bob", "age": 25, "city": "Los Angeles"},
        {"name": "Charlie", "age": 35, "city": "Chicago"}
    ]
"""

jsonCreator.createCsv(jsonInput, "csv_output/output_json.csv")
```
```csv
name,age,city
Hyunho,30,New York
Bob,25,Los Angeles
Charlie,35,Chicago
```
출력 경로의 상위 디렉터리는 자동으로 만들어집니다.

### 2️⃣ 병합 및 합치기
```kotlin
// 기능2. 2개 JSON 형식 문자열 CSV 파일로 변환
val mergeJsonCreator = generateMergeCsv()

val data1 = """
    [
        {"name": "John", "age": 30, "city": "New York", "country": "USA"}
    ]
"""
val data2 = """
    [
        {"name": "Alice", "age": 25, "city": "London", "occupation": "Engineer"},
        {"name": "Bob", "age": 35, "city": "Paris", "hobby": "Photography"}
    ]
"""

mergeJsonCreator.createMergedCsv(data1, data2, "csv_output/output_merge_json.csv")

// 3개 이상도 한 번에 병합할 수 있습니다
mergeJsonCreator.createMergedCsv(listOf(data1, data2, data3), "csv_output/output_merge_all.csv")
```
```csv
name,age,city,country,occupation,hobby
John,30,New York,USA,,
Alice,25,London,,Engineer,
Bob,35,Paris,,,Photography
```

### 3️⃣ CSV 포맷 설정
```kotlin
val options = FormattingOptions(
    delimiter = ';',          // 구분자
    encoding = "UTF-8",       // 인코딩
    lineTerminator = "\r\n",  // 행 구분자
    nullValue = "N/A",        // 빈 값 표기 (기본값: 빈 칸)
    byteOrderMark = true,     // Excel에서 한글이 깨질 때 true
    flatten = FlattenMode.BRACKET, // 중첩 값을 열로 펼치기
)

generateCsv("json", options).createCsv(jsonInput, "csv_output/output_formatted.csv")
```

### 4️⃣ 데이터 필터링
```kotlin
val criteria = FilterCriteria.of(Condition("city", "Chicago"))

val creator = generateCsv("json") as JsonToCsvCreator
creator.createCsv(jsonInput, "csv_output/output_filtered.csv", criteria)
```
조건이 여러 개면 모두 만족하는(AND) 레코드만 남고, 조건이 없으면 전체가 변환됩니다.

### 5️⃣ 중첩 값 펼치기
```kotlin
val json = """[{"id": 1, "addr": {"city": "Seoul"}, "tags": ["a", "b"]}]"""

generateCsv("json", FormattingOptions(flatten = FlattenMode.BRACKET)).convertToString(json)
```
```csv
id,addr.city,tags[0],tags[1]
1,Seoul,a,b
```
`FlattenMode.DOT`은 배열 인덱스도 점으로 잇습니다(`tags.0`). 기본값 `NONE`이면 중첩 값이 JSON 문자열 한 칸에 그대로 담깁니다.

### 6️⃣ 파일 대신 문자열과 스트림으로
모든 변환은 `String`, `Writer`, `OutputStream`, 파일 중 어디로든 내보낼 수 있고, `String`과 `Reader` 양쪽에서 읽을 수 있습니다. 넘긴 핸들은 닫지 않으므로 수명은 넘긴 쪽이 계속 쥡니다.

`Reader`를 사용하면 입력 전체를 별도 `String`으로 만들 필요는 없지만, 파서는 여전히 전체 JSON 트리와 레코드 목록을 메모리에 읽습니다. 메모리 사용량이 일정하게 유지되는 스트리밍 변환은 아닙니다.

```kotlin
// 문자열로 바로 받기
val csv: String = generateCsv("json").convertToString(jsonInput)

// 임시 파일 없이 HTTP 응답으로 바로
generateCsv("json").createCsv(jsonInput, response.outputStream)

// 큰 파일을 문자열에 담지 않고 읽기
File("big.json").reader().use { generateCsv("json").createCsv(it, "out.csv") }
```

### 7️⃣ CSV → JSON 역변환
```kotlin
val converter = generateJson()

converter.toJsonString("name,age\nJohn,30")   // [{"name":"John","age":30}]
converter.toRecords(csv)                       // List<Map<String, Any?>>
converter.convertFile("in.csv", "out.json")
```
숫자·불리언·`null`·중첩 JSON 칸을 원래 타입으로 되살립니다. `007`, `+1`, `010-1234-5678`처럼 숫자로 바꾸면 뜻이 달라지는 값은 문자열로 남습니다. 모든 칸을 문자열로 두려면 `CsvToJsonCreator(typeInference = false)`를 쓰세요.

CSV는 직사각형이라 "키가 없음"과 "값이 null"을 구분하지 못합니다. 레코드마다 키가 다르면 되읽을 때 모든 열의 합집합을 갖게 되며, 원래 모양이 더 중요하면 `CsvToJsonCreator(includeNullFields = false)`로 빈 키를 뺄 수 있습니다. 다만 원래 있던 `null` 값도 함께 사라집니다.

### 8️⃣ Spring Boot
스타터를 추가하면 변환기가 자동 설정됩니다. `@Bean` 을 직접 만들 필요가 없습니다.

```kotlin
@Service
class ReportService(
    private val csvCreator: CsvCreator,          // JSON → CSV
    private val converter: CsvToJsonConverter,   // CSV → JSON
) {
    fun export(json: String): String = csvCreator.convertToString(json)
}
```

포맷은 `application.yml` 에서 정합니다.

```yaml
json-csv-bridge:
  delimiter: ";"
  line-terminator: "\r\n"
  null-value: "N/A"
  byte-order-mark: true
  flatten: bracket
```

`CsvCreator`, `MergeCsvCreator`, `CsvToJsonConverter`, `CsvCreatorFactory`,
`FormattingOptions` 이 모두 빈으로 등록됩니다. 전부 "같은 타입의 빈이 없을 때만" 등록되므로,
`FormattingOptions` 빈을 직접 정의하면 그쪽 설정이 전체에 적용됩니다.

코어 라이브러리는 그대로 Spring 과 무관합니다. Spring 에 의존하는 것은 스타터뿐입니다.

## What's new in v2.2.0
- `io.github.hyunolike`를 사용하는 Maven Central 배포 설정을 추가했습니다. 실제 Central 배포는 대기 중이며, 현재 사용할 JitPack 모듈 좌표는 위에 안내했습니다.
- `json-csv-bridge-spring-boot-starter` 모듈을 추가했습니다. 자동 설정, `application.yml` 설정 항목, IDE 자동완성을 지원합니다.
- 코어 라이브러리는 변경이 없습니다. v2.1.0 과 API·동작이 같습니다.

## What's new in v2.1.0
추가만 있습니다. v2.0.0의 동작이 바뀐 것은 없습니다.

- 기존 파일 경로에 더해 `String`, `Writer`, `OutputStream`으로 출력하고 `Reader`에서 입력받습니다.
- 반대 방향을 위한 `CsvToJsonConverter` / `generateJson()`을 추가했습니다.
- `FormattingOptions.flatten`으로 중첩 객체와 배열을 열로 펼칩니다.

## Migrating to v2.0.0
v1.x에서 올라올 때 달라지는 동작입니다.

| 항목 | v1.0.0 | v2.0.0 |
| --- | --- | --- |
| CSV 열 순서 | 해시 순서라 입력과 다르게 섞임 | 입력 JSON의 키 순서 유지 |
| 빈 값 표기 | 문자열 `NULL` | 빈 칸 (`FormattingOptions.nullValue`로 변경 가능) |
| 중첩 객체/배열 | `{c=Seoul}` 같은 객체 문자열 | JSON 문자열 (`{"c":"Seoul"}`) |
| 헤더 이스케이프 | 없음 (키에 `,`가 있으면 열이 깨짐) | RFC 4180 규칙으로 인용 |
| 단일 JSON 객체 입력 | 예외 | 레코드 1건으로 변환 |
| 빈 입력 | 파일을 만들지 않음 | 빈 파일 생성 |
| `MergeCsvCreator.createCsv` | `UnsupportedOperationException` | 입력 1개짜리 병합으로 동작 |
| Spring 의존성 | `spring-boot-starter-web` 전이 | 없음 (컴파일 시점에만 사용) |
| 로그 | `println` | SLF4J (`debug` 레벨) |

`JsonToCsvCreator` 생성자에서 쓰이지 않던 `CsvFormatter` 파라미터가 빠졌습니다. 변환기를 직접 `new` 하지 않고 `generateCsv` / `generateMergeCsv`로 만들었다면 영향이 없습니다.

## Contributing
```bash
./gradlew ktlintCheck test   # PR 전에 실행 (CI에서 동일하게 검사합니다)
```

## Learn more about JsonCSVBridge
### Get Involved
- 🚀[Contributing Guide](https://github.com/hyunolike/json-csv-bridge/discussions/33)
