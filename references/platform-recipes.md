# Cross-Platform Implementation Recipes

Copy-ready minimal patterns for **Jetpack Compose**, **React + Tailwind CSS**,
and **SwiftUI**.

---

## 1. Jetpack Compose (Android)

### A. Edge-to-Edge Aurora Backdrop (Crash-Safe)
```kotlin
val statusTop = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()
val bg = if (isDark) Color(0xFF0A0D14) else Color(0xFFF5F6FA)

Box(modifier = Modifier.fillMaxSize().background(bg)) {
    Canvas(
        modifier = Modifier
            .fillMaxWidth()
            .height(statusTop + 340.dp)
            .graphicsLayer { translationY = -scrollOffsetPx * 0.22f }
    ) {
        if (size.minDimension <= 1f) return@Canvas
        val w = size.width
        val h = size.height
        drawCircle(
            brush = Brush.radialGradient(
                colors = listOf(
                    if (isDark) Color(0x523872E8) else Color(0x6693BEFF),
                    Color.Transparent
                ),
                center = Offset(w * 0.16f, h * 0.10f),
                radius = w * 0.72f
            ),
            radius = w * 0.72f,
            center = Offset(w * 0.16f, h * 0.10f)
        )
        drawCircle(
            brush = Brush.radialGradient(
                colors = listOf(
                    if (isDark) Color(0x3074C6D4) else Color(0x52FED7B4),
                    Color.Transparent
                ),
                center = Offset(w * 0.90f, h * 0.18f),
                radius = w * 0.64f
            ),
            radius = w * 0.64f,
            center = Offset(w * 0.90f, h * 0.18f)
        )
        drawRect(
            brush = Brush.verticalGradient(
                colors = listOf(Color.Transparent, bg),
                startY = h * 0.48f,
                endY = h
            )
        )
    }
    // LazyColumn contentPadding top = statusTop + 14.dp
}
```

### B. Translucent Specular-Rim Card (`0°` Alignment)
```kotlin
val glass = if (isDark) Color.White.copy(alpha = 0.075f) else Color.White.copy(alpha = 0.76f)
val rim = if (isDark) Color.White.copy(alpha = 0.12f) else Color.White.copy(alpha = 0.92f)

Column(
    modifier = Modifier
        .shadow(
            elevation = if (isDark) 0.dp else 14.dp,
            shape = RoundedCornerShape(24.dp),
            ambientColor = Color(0xFF0F172A).copy(alpha = 0.08f),
            spotColor = Color(0xFF0F172A).copy(alpha = 0.08f)
        )
        .clip(RoundedCornerShape(24.dp))
        .background(glass)
        .border(0.5.dp, rim, RoundedCornerShape(24.dp))
        .padding(15.dp)
) { /* card content */ }
```

### C. Dual-Style Instant Switcher
```kotlin
enum class HomeStyle(val id: String, val label: String) {
    AURORA("AURORA", "光晕融合"),
    EDITORIAL("EDITORIAL", "杂志纸感")
}

Crossfade(
    targetState = homeStyle,
    animationSpec = tween(260),
    label = "home_style_switch"
) { style ->
    when (style) {
        HomeStyle.AURORA -> AuroraHomeContent(...)
        HomeStyle.EDITORIAL -> EditorialHomeContent(...)
    }
}
```

---

## 2. React + Tailwind CSS (Web / PWA)

### A. Seamless Aurora Header Canvas
```tsx
<section className="relative min-h-screen overflow-hidden bg-[#F5F6FA] dark:bg-[#0A0D14] text-[#111622] dark:text-[#F3F6FB]">
  <div className="pointer-events-none absolute inset-x-0 top-0 h-[340px] overflow-hidden">
    <div className="absolute -top-20 -left-16 h-[260px] w-[300px] rounded-full bg-[#93BEFF]/45 dark:bg-[#3872E8]/35 blur-3xl" />
    <div className="absolute -top-12 -right-16 h-[240px] w-[280px] rounded-full bg-[#FED7B4]/38 dark:bg-[#74C6D4]/20 blur-3xl" />
    <div className="absolute inset-0 bg-gradient-to-b from-transparent via-transparent to-[#F5F6FA] dark:to-[#0A0D14]" />
  </div>
  <main className="relative z-10 mx-auto max-w-md px-5 pt-10 pb-24">
    {/* Open hero, glass bento row, frameless hairline list */}
  </main>
</section>
```

### B. Frameless Hairline List
```tsx
<ul className="divide-y divide-[#111622]/[0.07] dark:divide-white/[0.08]">
  {items.map((item) => (
    <li key={item.id} className="flex items-center justify-between py-3">
      <div>
        <div className="text-[15px] font-medium">{item.title}</div>
        <div className="text-xs text-[#5D667A] dark:text-[#9AA6BE]">{item.sub}</div>
      </div>
      <button className="h-8 w-8 rounded-full bg-white/75 dark:bg-white/[0.08]" />
    </li>
  ))}
</ul>
```

### C. Quiet Editorial Paper Texture
```css
.paper-grain {
  background-color: #F6F4EF;
  background-image:
    repeating-linear-gradient(0deg, rgba(28, 25, 23, 0.018) 0 1px, transparent 1px 3px),
    repeating-linear-gradient(90deg, rgba(28, 25, 23, 0.014) 0 1px, transparent 1px 4px);
}
```

---

## 3. SwiftUI (iOS)

```swift
ZStack(alignment: .top) {
    Color(isDark ? .init(red: 0.04, green: 0.05, blue: 0.08)
                 : .init(red: 0.96, green: 0.96, blue: 0.98))
        .ignoresSafeArea()

    RadialGradient(
        colors: [Color.blue.opacity(isDark ? 0.30 : 0.24), .clear],
        center: .topLeading, startRadius: 10, endRadius: 320
    )
    .frame(height: 360)
    .ignoresSafeArea(edges: .top)

    // Translucent 0.5pt specular-rim card:
    RoundedRectangle(cornerRadius: 24, style: .continuous)
        .fill(.ultraThinMaterial)
        .overlay(
            RoundedRectangle(cornerRadius: 24, style: .continuous)
                .stroke(Color.white.opacity(isDark ? 0.14 : 0.85), lineWidth: 0.5)
        )
        .shadow(color: Color.black.opacity(isDark ? 0 : 0.07), radius: 22, y: 10)
}
```
