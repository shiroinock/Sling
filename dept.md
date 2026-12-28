# dept: 314

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **314** = major 2 × 30 + minor 38 × 3 + patch 140 × 1
- 22 / 34 パッケージが遅れている、3.6 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 160 | `@types/node` | 24.19.2 | 26.6.12 | 2 | 15 | 55 | 0.2 | dev |
| 54 | `lucide-react` | 1.78.0 | 1.96.0 | 0 | 18 | 0 | 0.1 | dev |
| 9 | `@radix-ui/react-select` | 2.4.1 | 2.5.3 | 0 | 1 | 6 | 0.2 | prod |
| 9 | `vite` | 8.3.8 | 8.4.6 | 0 | 1 | 6 | 0.1 | dev |
| 7 | `@radix-ui/react-collapsible` | 1.2.1 | 1.2.8 | 0 | 0 | 7 | 0.2 | prod |
| 7 | `@radix-ui/react-dialog` | 1.3.1 | 1.3.8 | 0 | 0 | 7 | 0.2 | prod |
| 7 | `@radix-ui/react-radio-group` | 1.5.1 | 1.5.8 | 0 | 0 | 7 | 0.2 | prod |
| 7 | `@radix-ui/react-scroll-area` | 1.4.0 | 1.4.7 | 0 | 0 | 7 | 0.2 | prod |
| 7 | `@radix-ui/react-switch` | 1.4.1 | 1.4.8 | 0 | 0 | 7 | 0.2 | prod |
| 7 | `@radix-ui/react-tabs` | 1.2.1 | 1.2.8 | 0 | 0 | 7 | 0.2 | prod |
| 6 | `@radix-ui/react-label` | 2.1.17 | 2.1.23 | 0 | 0 | 6 | 0.2 | prod |
| 6 | `@radix-ui/react-slot` | 1.5.0 | 1.5.6 | 0 | 0 | 6 | 0.2 | dev |
| 5 | `@playwright/test` | 1.65.1 | 1.66.1 | 0 | 1 | 2 | 0.1 | dev |
| 4 | `@biomejs/biome` | 2.6.8 | 2.6.12 | 0 | 0 | 4 | 0.1 | dev |
| 4 | `@types/react` | 19.3.0 | 19.3.4 | 0 | 0 | 4 | 0.3 | dev |
| 4 | `@vitejs/plugin-react` | 6.3.0 | 6.4.0 | 0 | 1 | 1 | 0.1 | dev |
| 3 | `typescript` | 7.0.2 | 7.1.2 | 0 | 1 | 0 | 0.4 | dev |
| 2 | `postcss` | 8.5.33 | 8.5.35 | 0 | 0 | 2 | 0.1 | dev |
| 2 | `react-dropzone` | 20.2.1 | 20.2.3 | 0 | 0 | 2 | 0.1 | prod |
| 2 | `tailwind-merge` | 3.7.1 | 3.7.3 | 0 | 0 | 2 | 0.0 | dev |
| 1 | `autoprefixer` | 10.7.0 | 10.7.1 | 0 | 0 | 1 | 0.0 | dev |
| 1 | `zustand` | 5.1.0 | 5.1.1 | 0 | 0 | 1 | 0.1 | prod |

<details>
<summary>最新の依存(12 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `@tailwindcss/postcss` | 4.3.5 | prod |
| `@types/file-saver` | 2.0.7 | dev |
| `@types/react-dom` | 19.3.0 | dev |
| `@types/uuid` | 11.0.0 | dev |
| `class-variance-authority` | 0.7.1 | dev |
| `clsx` | 2.1.1 | dev |
| `file-saver` | 2.0.5 | prod |
| `react` | 19.3.1 | prod |
| `react-dom` | 19.3.1 | prod |
| `tailwindcss` | 4.3.5 | dev |
| `uuid` | 14.0.3 | prod |
| `zod` | 4.6.7 | prod |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
