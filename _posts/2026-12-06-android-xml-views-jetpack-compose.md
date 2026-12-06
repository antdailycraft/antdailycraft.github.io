---
layout: post
title: "버튼을 한 번 누르면 어디가 바뀔까? Android XML과 Jetpack Compose 비교"
date: "2026-12-06T00:00:00+09:00"
author: picsen
categories: [tutorial]
tags: [Android, Kotlin, Jetpack Compose, XML]
description: "같은 카운터를 XML과 Compose로 구현해 화면 갱신과 상태 복원을 비교하고, 기존 앱에서 어느 화면부터 전환할지 살펴본다."
ai_assisted: true
last_verified_at: "2026-12-06"
---

버튼에 ‘횟수 0’이 보인다. 한 번 누르면 ‘횟수 1’이 되고, 휴대전화를 가로로 돌려도 1이 남아야 한다. 이 작은 요구사항에는 두 가지 일이 들어 있다. 횟수를 기억하는 일과 그 숫자를 화면에 보여 주는 일이다. Android의 전통적인 View와 Jetpack Compose는 첫 번째 일을 같은 코드에 맡길 수 있다. 차이는 두 번째 일에서 드러난다.

## 두 화면이 공유하는 숫자

ViewModel은 화면을 다시 만들 때도 데이터를 이어 주는 객체다. 아래에서는 SavedStateHandle에 작은 정수 하나를 넣고, 값이 바뀔 때마다 최신 값을 전달하는 StateFlow를 화면에 공개한다. 두 예시는 각각 독립적인 Activity에서 같은 모델 클래스를 사용한다.

```kotlin
class CounterModel(private val saved: SavedStateHandle) : ViewModel() {
    val count = saved.getStateFlow("count", 0)

    fun increment() {
        saved["count"] = count.value + 1
    }
}
```

화면 회전은 ViewModel만으로도 견딘다. 시스템이 백그라운드 앱의 프로세스를 종료했다가 저장된 화면을 복원할 때는 SavedStateHandle이 값을 돌려준다. 사용자가 작업을 닫고 나중에 새로 시작해도 남아야 하는 기록이라면 데이터베이스 같은 영구 저장소가 필요하다.

## XML로 버튼을 선언하고 View Binding으로 글자 바꾸기

XML도 선언형이다. 아래의 `res/layout/activity_counter.xml`은 버튼의 종류와 크기를 기술한다. Android는 이 설계로 실제 Button 객체를 만들고, View Binding은 XML의 ID에 맞춰 그 객체에 접근할 수 있는 코드를 생성한다.

```xml
<Button xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/counter"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />
```

여기서는 버튼 자체가 레이아웃의 최상위 요소라서 바인딩의 `root`가 곧 Button이다. 숫자가 도착할 때마다 Kotlin이 이 객체의 text 속성을 직접 바꾼다. 이 갱신 단계가 명령형이다.

```kotlin
class CounterActivity : ComponentActivity() {
    private val model: CounterModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val binding = ActivityCounterBinding.inflate(layoutInflater)
        setContentView(binding.root)
        binding.root.setOnClickListener { model.increment() }
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                model.count.collect { count ->
                    binding.root.text = "횟수 $count"
                }
            }
        }
    }
}
```

## Compose에서는 숫자로 버튼 모양을 표현한다

```kotlin
class CounterComposeActivity : ComponentActivity() {
    private val model: CounterModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val count by model.count.collectAsStateWithLifecycle()
            CounterButton(count, model::increment)
        }
    }
}

@Composable
fun CounterButton(count: Int, onIncrement: () -> Unit) {
    Button(onClick = onIncrement) {
        Text("횟수 $count")
    }
}
```

버튼을 누르면 두 예시 모두 모델의 숫자만 올린다. Compose에서는 관찰하던 값이 달라지면 그 값을 읽는 화면 코드를 필요한 범위에서 다시 평가한다. 이를 **재구성**이라고 한다. 버튼 객체를 찾아 글자를 바꾸는 줄이 사라지고, 현재 숫자에 어떤 글자가 대응하는지가 함수 안에 남는다. 함수는 여러 번 실행될 수 있으므로 클릭 횟수 증가나 네트워크 요청을 함수 본문에서 바로 실행하면 안 된다.

두 코드 모두 화면이 STARTED 이상일 때 값을 수집하고, 그 아래로 내려가면 수집을 멈춘다. 돌아오면 StateFlow의 최신 숫자를 받는다. Compose 함수 안에서만 잠시 쓸 값은 remember로 재구성 사이에 보관할 수 있다. 회전이나 시스템의 화면 복원까지 필요한 작은 입력값에는 rememberSaveable이 맞는다. 예제의 횟수는 모델이 이미 소유하므로 버튼 안에 두 번째 사본을 두지 않는다.

예시는 import와 프로젝트 설정을 생략했다. View 쪽은 View Binding을 켜고, Compose 쪽은 Activity Compose, Material 3, lifecycle-runtime-compose를 사용한다. 블로그에 실린 코드이며 Android 앱 컴파일과 기기 실행은 검증 범위에 포함하지 않았다.

## 팀이 선택할 때 달라지는 비용

| 판단할 일 | XML + View Binding | Jetpack Compose |
| --- | --- | --- |
| 화면 변경 | XML에서 구조를 편집하고 상태별 속성 대입을 확인한다 | 함수의 입력과 각 상태가 만드는 화면을 함께 읽는다 |
| 회귀 테스트 | Espresso로 ID를 찾아 클릭한 뒤 버튼 글자를 검사한다 | Compose 테스트에서 의미 정보로 버튼을 찾아 클릭한 뒤 바뀐 글자를 검사한다 |
| 접근성 | 기본 Button의 역할과 텍스트를 활용하고 직접 만든 View의 읽기 순서를 확인한다 | 기본 Button의 역할을 활용하고 여러 요소의 의미 정보가 합쳐질 때 읽히는 이름을 확인한다 |
| 도입 비용 | 검증된 화면과 기존 테스트, 팀의 디버깅 경험을 재사용한다 | 상태 설계와 새 테스트 도구를 익히고 혼용 기간에는 두 방식의 테마를 맞춘다 |

두 구현을 비교하는 첫 테스트는 간단하다. ‘횟수 0’을 누른 뒤 ‘횟수 1’을 찾고, 화면을 회전한 뒤에도 같은 글자가 있는지 본다. 이어 TalkBack을 켜고 버튼으로 이동해 역할과 현재 횟수를 들을 수 있는지 확인한다. 시각적으로 같은 버튼이라도 아이콘을 추가하거나 클릭 영역을 중첩하면 읽는 내용이 달라질 수 있다.

성능은 실제로 바꾸려는 화면에서 잰다. 예를 들어 상품 목록이라면 같은 기기와 데이터, 같은 최적화 조건의 릴리스용 빌드에서 Macrobenchmark로 첫 화면 표시 시간과 스크롤 중 프레임 시간을 반복 측정한다. 재구성 횟수는 느린 구간을 조사할 단서다. 사용자가 경험한 지연 시간은 프레임 측정값으로 판단한다.

## 2026년의 Compose-first는 어디까지인가

2026년 12월 6일 공식 문서를 확인했다. Google은 새 UI 도구와 문서, 샘플을 Compose 중심으로 만든다. TextView와 ListView 같은 기존 위젯 도구 모음은 매우 중요한 수정 위주의 유지보수 단계다. RecyclerView, Fragment 등 공식 목록에 든 View 기반 Jetpack 라이브러리도 중요한 수정 위주로 관리한다. 반면 Compose 아래에서도 쓰이는 android.view 기반 기능은 계속 지원한다. 이 정책은 기존 앱의 XML 레이아웃을 제거하라는 폐지 일정이 아니다. [Android의 Compose-first 정책과 대상 목록](https://developer.android.com/develop/ui/compose/first)

11월 로드맵에서 스크린샷 테스트 개선은 집중 개발 항목이고 공통 테스트 지원은 후순위 계획이다. Compose 접근성 검사 지원은 이미 제공한 기능 열에 있다. 계획의 우선순위는 바뀔 수 있다. 실제 배포판을 고를 때는 릴리스 기록을 따로 본다. 12월 2일 나온 Compose UI **1.13.1**은 최신 안정판이고, 같은 날 나온 **1.14.0-alpha02**는 다음 버전을 시험하는 알파판이다. 이 번호는 Compose UI 라이브러리 기준이다. [2026년 11월 로드맵](https://developer.android.com/jetpack/androidx/compose-roadmap) · [Compose UI 릴리스 기록](https://developer.android.com/jetpack/androidx/releases/compose-ui)

## 기존 앱이라면 어느 화면부터 옮길까

새 설정 화면처럼 입력과 결과가 분명하고 기존 위젯 의존성이 적은 곳은 Compose를 시작하기 좋다. 기존 Fragment 안에 ComposeView를 넣고 setContent로 새 영역만 그릴 수 있다. 이때 Fragment의 뷰가 사라질 때 Compose 화면도 정리되도록 DisposeOnViewTreeLifecycleDestroyed 전략을 적용한다. 같은 ViewModel을 사용하면 데이터 저장 방식까지 한꺼번에 바꿀 필요가 없다. [공식 점진 전환 전략](https://developer.android.com/develop/ui/compose/migrate/strategy) · [View 안에서 Compose 사용하기](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views)

반대로 새 화면에서 기존 차트 SDK가 제공하는 View가 꼭 필요하다면 AndroidView의 factory에서 그 View를 만들고 update에서 최신 데이터를 적용할 수 있다. 이미 안정적으로 운영하는 결제 화면처럼 수정 빈도가 낮고 기기별 검증 비용이 큰 곳은 기존 구현을 유지할 이유가 충분하다. 첫 전환 화면에서 회전 복원, 화면 읽기, 성능 테스트를 통과하는 데 든 시간을 기록하면 다음 화면의 전환 비용도 더 현실적으로 판단할 수 있다. [Compose 안에서 View 사용하기](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose)
