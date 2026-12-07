---
title: Unity Debug Log 拓展實作細節
date: 2026-12-07 15:37:50
tags: [Unity, C#]
---

## 前言

開發時除錯，除了下斷點，很多時候依賴 `console.log`、`Console.WriteLine` 這類方法輸出文字來確認結果，在 Unity 開發也不例外。

但是會遇到幾個問題：

- `GC` 效能損，`string` 實體造成的記憶體浪費
- 呼叫 `Log` 效能損
- 開發者訊息被使用者看到

除了被濫用導致 `Log` 轟炸的情況（無法避免，這是開發習慣不良），這些問題都是要在發布時修正的，這篇記錄一下解決方案與細節。

## `Debug.Log` 套殼

為了方便使用，將套殼用泛型的方式重新寫成拓展方法。

### `ConditionalAttribute`

很多人會習慣用 `[Conditional]` 屬性來完成套殼，確實能在編譯期剔除方法呼叫：

```csharp
[System.Diagnostics.Conditional("UNITY_EDITOR")]
public static void Dbg<T>(this T target)
{
    UnityEngine.Debug.Log(target);
}
```

這個寫法在使用時會比較乾淨，而且完全不會有效能損失，因為方法呼叫會被剔除。

```csharp
void Update()
{
    this.transform.Dbg();
}
```

這個寫法固然不錯，但是沒辦法達成鏈式呼叫，因為 `ConditionalAttribute` 不能帶有回傳值。
所以這只是很單純的封裝，使用起來跟內建的 `Log` 方法沒什麼區別。

### 條件式編譯

為了實現鏈式呼叫，不使用 `ConditionalAttribute`，加上回傳值並寫上條件式編譯，在編譯時剔除 `Debug.Log` 的呼叫：

```csharp
public static T Dbg<T>(this T target)
{
#if UNITY_EDITOR
    UnityEngine.Debug.Log(target);
#endif

    return target;
}
```

這個寫法就能達成鏈式呼叫，可以把 `Dbg` 穿插在成員呼叫：

```csharp
void Update()
{
    this.transform
        .Dbg()
        .Translate(Vector3.forward);
}
```

發布後雖然沒有呼叫內部 `Log` 方法，但空方法呼叫依然會壓棧並跳轉。
而且 `struct` 型別還是會進行值複製，造成不必要的暫存器使用。

{% note purple %}

當然，拓展方法也可以約束 `T : struct` 並用 `ref parameter`、`ref return` 避免複製，但不是這篇討論的內容。

{% endnote %}

順帶一提，因為是使用泛型來寫這個套殼，在 `il2cpp` 下，為了減少程式碼，泛型會使用共用的 `Dbg<object>` 並夾帶 `metadata` 指標來解析型別資訊，進一步造成性能損。

解法是使用 `MethodImplAttribute` 在編譯期就強制程式碼內聯。

{% note purple %}

雖然空方法在編譯期通常會被優化掉，但還是可以透過強制內聯消除掉這個不確定性。

{% endnote %}

```csharp
using System.Runtime.CompilerServices;

[MethodImpl(MethodImplOptions.AggressiveInlining)]
public static T Dbg<T>(this T target)
{
#if UNITY_EDITOR
    UnityEngine.Debug.Log(target);
#endif

    return target;
}
```

## 剩餘補強

這就看開發者需求了，包含行數、表達式等，可以透過 `System.Runtime.CompilerServices` 的下的 `Caller*` 屬性來完成。

只需要注意一些特性雖然 `Rosyln Compiler` 已經支持，但沒有被寫進 `BCL` 內，需要自己補上。

例如 `CallerArgumentExpressionAttribute`，需要自己宣告：

```csharp CallerArgumentExpressionAttribute.cs
namespace System.Runtime.CompilerServices
{
    [AttributeUsage(AttributeTargets.Parameter, AllowMultiple = false, Inherited = false)]
    internal sealed class CallerArgumentExpressionAttribute : Attribute
    {
        public CallerArgumentExpressionAttribute(string parameterName)
        {
            ParameterName = parameterName;
        }

        public string ParameterName { get; }
    }
}
```

## 結語

這個 `Dbg` 拓展很大程度是學了 `rust` 後，使用 `dbg!` 巨集產生的想法。

所以當然還存在一些補強，例如格式化輸出、字串重複使用減少記憶體分配等，但不屬於這篇的範疇，所以不詳細解說。

{% note purple %}

`Asset Store` 也有賣一些 `Log` 強化的插件，但比起買來用，了解底層原理還是更有趣的。

{% endnote %}
