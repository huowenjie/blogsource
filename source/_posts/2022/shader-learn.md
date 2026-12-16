---
title: Shader 編程學習之路 -- 臨摹
date: 2022-10-10 10:50:00
tags: [Shader, Programming]
categories:
  - 計算機圖形學
---

本文主要是積累一些自己編寫的 Shader 習題示例。主要采用 vscode + shadertoy 擴展工具來實現，使用 GLSL 語言編寫，不定期更新。

<!-- more -->
## 參考資料

本文的參考資料為：  
1.[《The Book of Shaders》](https://thebookofshaders.com/)
2.[《Nathan Vaughn 的 shader 教程》](https://inspirnathan.com/topics/shaders/)

## 程序示例

### 1.Piet Mondria - Tableau (1921)

![](/image/2022/shader-learn/PietMondria.png)

這個圖案是該教程[形狀](https://thebookofshaders.com/07/?lan=ch)這一章節展示的示例，我將它實現以用作繪製矩形的練習，代碼如下：

``` GLSL
vec3 red = vec3(0.71, 0.14, 0.15);
vec3 yellow = vec3(0.99, 0.77, 0.2);
vec3 blue = vec3(0.0, 0.36, 0.6);
vec3 black = vec3(0.12, 0.14, 0.15);

/*
 * 繪製矩形
 *
 * st 當前 frag 歸一化座標
 * l 矩形長度
 * h 矩形高度
 * center 矩形中心點
 */
float rect(vec2 st, float l, float h, vec2 center) {
    float tl = (1.0 - l) * 0.5;
    float th = (1.0 - h) * 0.5;
    vec2 c = vec2(center.x - 0.5, 1.0 - center.y - 0.5);

    vec2 lb = step(vec2(tl + c.x, th + c.y), st);
    vec2 rt = step(st, vec2(1.0 - tl + c.x, 1.0 - th + c.y));

    return lb.x * lb.y * rt.x* rt.y;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    vec3 back = vec3(0.96, 0.93, 0.87);

    // 先混合背景色和主色塊
    back = mix(back, red, rect(st, 0.2, 0.4, vec2(0.1, 0.2)));
    back = mix(back, yellow, rect(st, 0.05, 0.4, vec2(0.975, 0.2)));
    back = mix(back, blue, rect(st, 0.3, 0.1, vec2(0.85, 0.95)));

    // 接下來是幾個覆蓋的黑色線條 橫向
    back = mix(back, black, rect(st, 1.0, 0.035, vec2(0.5, 0.2)));
    back = mix(back, black, rect(st, 1.0, 0.035, vec2(0.5, 0.4)));
    back = mix(back, black, rect(st, 0.8, 0.03, vec2(0.6, 0.9)));

    // 縱向
    back = mix(back, black, rect(st, 0.025, 0.4, vec2(0.06, 0.2)));
    back = mix(back, black, rect(st, 0.03, 1.0, vec2(0.2, 0.5)));
    back = mix(back, black, rect(st, 0.03, 1.0, vec2(0.7, 0.5)));
    back = mix(back, black, rect(st, 0.03, 1.0, vec2(0.95, 0.5)));

    fragColor = vec4(back, 1.0);
}
```
非常的簡單，主要是矩形繪製和 mix 函數的應用。

### 2.畫圓

效果如圖所示：
![](/image/2022/shader-learn/Circle.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;

    float len = distance(st, vec2(0.5));
    float pct = 1.0 - smoothstep(0.45, 0.5, len);
    vec3 back = vec3(pct);

    fragColor = vec4(back, 1.0);
}
```
直接通過 distance 函數配合 smoothstep 繪製一個邊界模糊的圓。

### 3.畫正方形（通過shaderToy這個平臺）

![](/image/2022/shader-learn/react.jpg)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    vec3 wihit = vec3(1.0);

    float pct = step(max(abs(st.x), abs(st.y)), 0.25);
    back = pct * wihit + (1.0 - pct) * back;

    fragColor = vec4(back, 1.0);
}
```
繪製矩形主要運用了 max(abs(x), abs(y)) =  r / 2 這個關係，其中 r 為矩形邊長。

### 4.邊緣模糊的圓環

![](/image/2022/shader-learn/CircleRing.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    vec3 white = vec3(1.0);

    float len = length(st);

    //if (len > 0.2 && len < 0.3)
    float pct = 1.0 - smoothstep(0.18, 0.2, len) * (1.0 - smoothstep(0.28, 0.3, len));
    back = pct * back + (1.0 - pct) * white; 

    fragColor = vec4(back, 1.0);
}
```
使用 smoothstep 來代替 if 語句。

### 5.奧運五環

![](/image/2022/shader-learn/Olympic.png)

``` GLSL
// 圓環，r 為半徑，offset 為圓心偏移量
float circleRing(vec2 st, float r, vec2 offset)
{
    vec2 pos = st - offset;
    float len = length(pos);
    float sdf = smoothstep(r - 0.02, r, len) * (1.0 - smoothstep(r, r + 0.02, len));
    return sdf;
}

// 矩形，l 為長，h為高，中心點 (0, 0)
float rect(vec2 st, float l, float h) 
{
    float horizontal = 1.0 - smoothstep(l - 0.01, l, abs(st.x));
    float vertical = 1.0 - smoothstep(h - 0.01, h, abs(st.y));
    float sdf = horizontal * vertical;
    return sdf;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 black = vec3(0.0);
    vec3 blue = vec3(0.1, 0.1, 0.8);
    vec3 red = vec3(0.8, 0.1, 0.1);
    vec3 yellow = vec3(0.9, 0.9, 0.1);
    vec3 green = vec3(0.1, 0.8, 0.1);

    vec3 back = vec3(0.0);

    // 奧運五環
    back = mix(back, vec3(1.0), rect(st, 0.4, 0.3));
    back = mix(back, blue, circleRing(st, 0.1, vec2(-0.15, 0.08)));
    back = mix(back, black, circleRing(st, 0.1, vec2(0.0, 0.08)));
    back = mix(back, red, circleRing(st, 0.1, vec2(0.15, 0.08)));
    back = mix(back, yellow, circleRing(st, 0.1, vec2(-0.08, -0.04)));
    back = mix(back, green, circleRing(st, 0.1, vec2(0.08, -0.04)));

    fragColor = vec4(back, 1.0);
}
```

這個圖案主要運用 mix 混合函數來實現，由於是純 2D 表示，所以並沒有考慮深度。也可以先單純采用距離場的方式計算出圖形的位置關係，然後再混合，這樣也可以得出相同的圖案：

``` GLSL
// 圓環，r 為外圈半徑，offset 為圓心偏移量
float circleRing(vec2 st, float r, vec2 offset)
{
    vec2 pos = st - offset;
    float d = length(pos);
    float d1 = d - r;
    float d2 = d - (r + 0.01);
    float sdf = max(-d1, d2);

    return sdf;
}

// 矩形
float rect(vec2 st, float l, float h)
{
    float d1 = abs(st.x) - l;
    float d2 = abs(st.y) - h;
    float sdf = max(d1, d2);

    return sdf;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 black = vec3(0.0);
    vec3 blue = vec3(0.1, 0.1, 0.8);
    vec3 red = vec3(0.8, 0.1, 0.1);
    vec3 yellow = vec3(0.9, 0.9, 0.1);
    vec3 green = vec3(0.1, 0.8, 0.1);

    vec3 back = vec3(0.0);

    float sdf1 = rect(st, 0.4, 0.3);
    float sdf2 = circleRing(st, 0.1, vec2(-0.15, 0.08));
    float sdf3 = circleRing(st, 0.1, vec2(0.0, 0.08));
    float sdf4 = circleRing(st, 0.1, vec2(0.15, 0.08));
    float sdf5 = circleRing(st, 0.1, vec2(-0.08, -0.04));
    float sdf6 = circleRing(st, 0.1, vec2(0.08, -0.04));

    // 奧運五環
    back = mix(back, vec3(1.0), 1.0 - smoothstep(0.0, 0.008, sdf1));
    back = mix(back, blue, 1.0 - smoothstep(0.0, 0.008, sdf2));
    back = mix(back, black, 1.0 - smoothstep(0.0, 0.008, sdf3));
    back = mix(back, red, 1.0 - smoothstep(0.0, 0.008, sdf4));
    back = mix(back, yellow, 1.0 - smoothstep(0.0, 0.008, sdf5));
    back = mix(back, green, 1.0 - smoothstep(0.0, 0.008, sdf6));

    fragColor = vec4(back, 1.0);
}
```
這樣更加簡潔一些，更少地調用 smoothstep 這些內置函數。

### 6.圖案的關係處理

#### 6.1求交集

兩個圖形求交集，效果如下：
![](/image/2022/shader-learn/Intersection.png)

``` GLSL
// 圓環，r 為外圈半徑，offset 為圓心偏移量
float circleRing(vec2 st, float r, vec2 offset)
{
    vec2 pos = st - offset;
    float d = length(pos);
    float d1 = d - r;
    float d2 = d - (r + 0.04);
    float sdf = max(-d1, d2);

    return sdf;
}

// 矩形
float rect(vec2 st, float l, float h)
{
    float d1 = abs(st.x) - l;
    float d2 = abs(st.y) - h;
    float sdf = max(d1, d2);

    return sdf;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = max(d1, d2);

    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```
我們分別用三種顏色表示圖形，較亮的那一部分為兩圖形的交集。求交集使用的函數是 max。

#### 6.2求並集

兩個圖形求交集，效果如下：
![](/image/2022/shader-learn/Union.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = min(d1, d2);

    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```
只需要調用 min 函數即可實現。

#### 6.3求補集

兩個圖形求交集，效果如下：
![](/image/2022/shader-learn/Comp.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = -d1;

    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```
直接對圓環距離場取負即可。用這個關係我們可以取矩形和環形補集的交集，可以得到如下圖案：

![](/image/2022/shader-learn/Sub.png)

``` GLSL
float sdf = max(-d1, d2);
```

#### 6.4XOR 異或關係

根據異或關係 “同 0 異 1” 的原則，我們可以推斷出兩個圖形異或的結果為其相交部分被去除：

![](/image/2022/shader-learn/Xor.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = min(max(-d1, d2), max(d1, -d2));

    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```

分別取圓環和矩形各自的補集相交，然後將結果合併即可。用邏輯關係表示為 A xor B = (A and not B) or (not A and B)，當然不止有這一種實現方法，讀者自行探索。

#### 6.5平滑接縫

有時候我們可以通過特殊的函數將兩個圖形的交接處變得更平滑：

![](/image/2022/shader-learn/Smoothxor.png)

``` GLSL
// a 和 b 分別為兩個圖形的有向距離場，k 為平滑因子
float smin(float a, float b, float k) {
  float h = clamp(0.5 + 0.5 * (b - a) / k, 0.0, 1.0);
  return mix(b, a, h) - k * h * (1.0 - h);
}

// smooth max
float smax(float a, float b, float k) {
  return -smin(-a, -b, k);
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = smin(smax(-d1, d2, 0.1), smax(d1, -d2, 0.1), 0.1);

    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```

將原有的 max 和 min 替換為 smax 和 smin 即可實現效果。這兩個函數直接取自 Nathan Vaughn 的博客 中實現的算法，數學原理暫不理解，還需要慢慢研究。

#### 6.6軸對稱

![](/image/2022/shader-learn/SymX.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);

    vec2 symX = vec2(-st.x, st.y);

    float d1 = circleRing(st, 0.2, vec2(0.2));
    float d2 = circleRing(symX, 0.2, vec2(0.2));
    float d3 = min(d1, d2);
    float d4 = rect(st, 0.2, 0.2);
    float sdf = min(max(-d3, d4), max(d3, -d4));
 
    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```

軸對稱操作的非常簡單，直接將輸入座標的 x 值取負，然後就可以得到關於 x 軸對稱的圖形，然後使用 min 取並集即可獲得結果。還有另一種方法，直接對輸入的座標 st 的 x 值取絕對值 abs(st.x)，這樣可以直接得到以下的效果：

![](/image/2022/shader-learn/Sym.png)

``` GLSL
void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);

    float d1 = circleRing(vec2(abs(st.x), st.y), 0.2, vec2(0.2));
    float d2 = rect(st, 0.2, 0.2);
    float sdf = min(max(-d1, d2), max(d1, -d2));
 
    back = mix(back, vec3(0.1, 0.2, 0.4), 1.0 - smoothstep(0.0, 0.005, d1));
    back = mix(back, vec3(0.1, 0.1, 0.2), 1.0 - smoothstep(0.0, 0.005, d2));
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - smoothstep(0.0, 0.005, sdf));
    fragColor = vec4(back, 1.0);
}
```
不過這樣做會切除該圖形在對稱象限的那部分。

### 7.畫心形

最簡單的心形我們采用 (x^2 + y^2 - 1)^3 - x^2 * y^3 = 0 這個公式來構造距離場：

![](/image/2022/shader-learn/Heart.png)

``` GLSL
// 心形 (x^2 + y^2 - 1)^3 - x^2 * y^3 = 0
float heart(vec2 st, float size, vec2 offset)
{
    vec2 pos = st - offset;

    // 直接計算距離場
    float xx = dot(pos.x, pos.x);
    float yy = dot(pos.y, pos.y);
    float yyy = pos.y * yy;
    float group = xx + yy - size;
    float sdf = dot(group, group) * group - xx * yyy;

    return sdf;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);
    float sdf = heart(st, 0.05, vec2(0.0));
 
    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - step(0.0, sdf));
    fragColor = vec4(back, 1.0);
}
```
比較奇怪的是這個形狀無法使用 smoothstep 來消除鋸齒，可能是不規則圖形的緣故，可能需要更高深的插值技巧，有待研究。

### 8.五角星

![](/image/2022/shader-learn/Star5.png)

``` GLSL
// 繪製五角星，同樣出自 Inigo Quilez 的網站
float sdStar5(vec2 st, float r, float rf)
{
    const vec2 k1 = vec2(0.809016994375, -0.587785252292);
    const vec2 k2 = vec2(-k1.x, k1.y);
    st.x = abs(st.x);
    st -= 2.0 * max(dot(k1, st), 0.0) * k1;
    st -= 2.0 * max(dot(k2, st), 0.0) * k2;
    st.x = abs(st.x);
    st.y -= r;
    vec2 ba = rf * vec2(-k1.y, k1.x) - vec2(0, 1);
    float h = clamp(dot(st, ba) / dot(ba, ba), 0.0, r);
    return length(st - ba * h) * sign(st.y * ba.x - st.x * ba.y);
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x *= (iResolution.x / iResolution.y);
    st = 2.0 * st - 1.0;

    float sdf = sdStar5(st, 0.5, 0.4);
    vec3 back = vec3(1.0 - smoothstep(0.0, 0.02, sdf));

    fragColor = vec4(back, 1.0);
}
```

### 9.線段

![](/image/2022/shader-learn/Line.png)

``` GLSL
// 線段距離場，w 為線段寬度
float line(vec2 p, vec2 a, vec2 b, float w)
{
    vec2 ap = p - a;
    vec2 ab = b - a;

    // |t| / |ab| 結果必然小於 1.0
    float t = clamp(dot(ap, ab) / dot(ab, ab), 0.0, 1.0);
    vec2 at = t * ab;
    float sdf = length(ap - at);

    return sdf - w;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);    
    float sdf = line(st, vec2(-0.2), vec2(0.2), 0.005);

    back = mix(back, vec3(0.2, 1.0, 1.0), 1.0 - step(0.0, sdf));
    fragColor = vec4(back, 1.0);
}
```
利用向量的方式來求任意一點到線段的距離。

### 10.貝賽爾曲線

![](/image/2022/shader-learn/Bezier.png)

``` GLSL
float dot2(vec2 v) {
    return dot(v, v);
}

// 貝塞爾曲線 f(u) = p0 * (1 - u) ^ 2 + 2 * p1 * u * (1 - u) + p2 * u ^ 2
// A、p1 和 p2 分別三個控制點
float bezier(vec2 pos, vec2 p0, vec2 p1, vec2 p2)
{
    vec2 a = p1 - p0;
    vec2 b = p0 - 2.0 * p1 + p2;
    vec2 c = a * 2.0;
    vec2 d = p0 - pos;
    float kk = 1.0 / dot(b, b);
    float kx = kk * dot(a, b);
    float ky = kk * (2.0 * dot(a,a) + dot(d, b)) / 3.0;
    float kz = kk * dot(d, a);
    float res = 0.0;
    float p = ky - kx * kx;
    float p3 = p * p * p;
    float q = kx * (2.0 * kx * kx - 3.0 * ky) + kz;
    float h = q * q + 4.0 * p3;
    if(h >= 0.0) { 
        h = sqrt(h);
        vec2 x = (vec2(h, -h) - q) / 2.0;
        vec2 uv = sign(x) * pow(abs(x), vec2(1.0 / 3.0));
        float t = clamp(uv.x + uv.y - kx, 0.0, 1.0);
        res = dot2(d + (c + b * t) * t);
    } else {
        float z = sqrt(-p);
        float v = acos(q / (p * z * 2.0)) / 3.0;
        float m = cos(v);
        float n = sin(v) * 1.732050808;
        vec3  t = clamp(vec3(m + m, -n - m, n - m) * z - kx, 0.0, 1.0);
        res = min(dot2(d + (c + b * t.x) * t.x),
                  dot2(d + (c + b * t.y) * t.y));
        // the third root cannot be the closest
        // res = min(res,dot2(d+(c+b*t.z)*t.z));
    }
    return sqrt(res) - 0.01;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x = st.x * (iResolution.x / iResolution.y);
    st -= 0.5;

    vec3 back = vec3(0.0);    
    float sdf = bezier(st, vec2(-0.2), vec2(0.0, 0.4), vec2(0.2, -0.2));

    back = mix(back, vec3(0.02, 1.0, 1.0), 1.0 - step(0.0, sdf));
    fragColor = vec4(back, 1.0);
}
```

貝塞爾曲線的 shader 實現直接引用自 [Inigo Quilez's](https://iquilezles.org/) 大神的實現，其中的數學原理還需要慢慢學習研究。

### 11.棋盤紋理

![](/image/2022/shader-learn/Check.png)

``` GLSL
vec2 tile(vec2 st, vec2 zoom)
{
    st *= zoom;
    return fract(st);
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x *= (iResolution.x / iResolution.y);
    st = 4.0 * st;

    st = tile(st, vec2(1.0));
    vec3 back = vec3(0.0);

    vec2 oe = step(vec2(0.5), mod(st, vec2(2.0)));
    back = vec3(min((1.0 - min(oe.x, oe.y)), max(oe.y, oe.x)));

    fragColor = vec4(back, 1.0);
}
```
使用 y = mod(x, 2.0) 來判斷奇偶性。

### 12.隨機噪聲

![](/image/2022/shader-learn/Noise.png)

``` GLSL
float random(vec2 st)
{
    float r = fract(
        sin(
            dot(st, vec2(10.0, 10.3))
        ) * 300000.0
    );
    return r;
}

void mainImage(out vec4 fragColor, in vec2 fragCoord)
{
    vec2 st = fragCoord / iResolution.xy;
    st.x *= (iResolution.x / iResolution.y);
    st = 2.0 * st;

    float rd = random(st);
    vec3 back = vec3(rd);

    fragColor = vec4(back, 1.0);
}
```
采用 y = fract(sin(x) * n) 來生成偽隨機數。
