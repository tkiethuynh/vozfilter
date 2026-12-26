# VozFilter

A filter list for **uBlock Origin**, **AdGuard**, and compatible ad blockers that hides clickbait journalism threads, inline/sidebar ads, forum notices, and noisy spam comments on [voz.vn](https://voz.vn).

<p align="center">
  <img src="docs/before-after.png" alt="VozFilter before and after preview" width="820" />
</p>

## What It Hides

- **Clickbait & tabloid threads** in **F33 (Điểm báo)** using Unicode-normalized title matching (`:has-text(...)`).
- **Forum ads & clutter**: `.adsbypubpower` banners, `.p-body-sidebar`, and `.js-notices` announcement banners.
- **Selected spam/noise accounts** using `:abp-contains(...)` comment filtering.

## Subscribe

Add this raw filter list URL to **uBlock Origin** (*Filter lists → Import*) or **AdGuard** (*Filters → Custom*):

```text
https://raw.githubusercontent.com/tkiethuynh/vozfilter/main/vozfilter.txt
```

## Notes

- Compatible with uBlock Origin, AdGuard, and other ABP-syntax blockers that support `:has-text()` / `:-abp-contains()`.
- Filter rules live in [`vozfilter.txt`](vozfilter.txt). Contributions and PRs for false positives or new clickbait patterns are welcome.
