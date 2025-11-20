## 모서리를 둥글게 해야할 때는 Modifier.clip을 사용한다.

사유: 클릭 이벤트 추가될 경우, 리플 효과가 모서리를 벗어날 수 있다.

### Don’t ❌

```kotlin
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box(
        modifier =
            Modifier
                .size(200.dp)
                .background(color = Color.White),
        contentAlignment = Alignment.Center,
    ) {
        Box(
            modifier =
                Modifier
                    .size(100.dp)
                    .background(color = Color.Yellow, shape = RoundedCornerShape(10.dp))
                    .clickable{},
        )
    }
}
```

![gif1](https://github.com/user-attachments/assets/b7cea572-ef64-4841-a07a-48d68eb88001)

### Do ✅

```kotlin
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box(
        modifier =
            Modifier
                .size(200.dp)
                .background(color = Color.White),
        contentAlignment = Alignment.Center,
    ) {
        Box(
            modifier =
                Modifier
                    .size(100.dp)
                    .clip(shape = RoundedCornerShape(10.dp))
                    .background(color = Color.Yellow)
                    .clickable {},
        )
    }
}
```

![gif2](https://github.com/user-attachments/assets/a70f7ee2-e750-4d12-b063-080d3c3b5256)

## Modifier.padding은 최소한의 호출로 사용한다.

사유: 코드가 길어지는걸 막기 위함

### Don’t ❌

```kotlin
@Preview
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box(
        modifier =
            Modifier
                .padding(vertical = 10.dp)
                .padding(top = 3.dp),
    ) {}
}
```

### Do ✅

```kotlin
@Preview
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box(
        modifier =
            Modifier
                .padding(top = 3.dp, start = 10.dp, end = 10.dp),
    ) {}
}
```

## content가 있을 경우 content를 후행 람다로 사용한다.

### Don’t ❌

```kotlin
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box(content = {
        Text("Hello World!")
    })
}
```

### Do ✅

```kotlin
@Composable
fun Test(modifier: Modifier = Modifier) {
    Box {
        Text("Hello World!")
    }
}
```

## @Preview 컴포저블의 가시성은 private으로 하고, 이름 뒤에 Preview를 붙인다.

사유: 일관성

### Don’t ❌

```kotlin
@Preview
@Composable
fun Test() {
}
```

### Do ✅

```kotlin
@Preview
@Composable
private fun TestPreview() {
}
```

## @Preview 대신 @PreviewLightDark를 사용한다.

사유: 다크모드 대응을 확인하기 위함

### Don’t ❌

```kotlin
@Preview
@Composable
private fun TestPreview() {}
```

### Do ✅

```kotlin
@PreviewLightDark
@Composable
private fun TestPreview() {
}
```