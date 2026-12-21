# skills

My personal skills for Claude Code and other coding agents.

Each skill lives in `skills/<name>/SKILL.md`.

## Usage

```sh
npx skills add H-ymt/skills
```

## サービス・Webアプリ・LPの企画

まとめて使う場合は次の6つを同じ階層にインストールします。

```sh
pnpm dlx skills add H-ymt/skills --skill product-planning customer-discovery value-proposition product-scope customer-journey hypothesis-validation
```

Codex では [`$product-planning`](skills/product-planning/SKILL.md) に「会員名簿アプリを考えている。何から決める？」のように相談できます。必要なスキルを選んで読み、話が進むと別のスキルも使います。

Codex では入口の `$product-planning` は明示したときだけ起動します。以下の5つは自然文でも単独で使えます。自然文での自動選択はエージェントによって異なります。

| 相談例 | Codex での指定 |
| --- | --- |
| 顧客理解を深めたい。直近の問い合わせから考えたい | [`$customer-discovery`](skills/customer-discovery/SKILL.md) |
| 維持費と管理の手間、どちらを訴求する？ | [`$value-proposition`](skills/value-proposition/SKILL.md) |
| 出欠機能は初期版に必要？ | [`$product-scope`](skills/product-scope/SKILL.md) |
| 無料診断に申し込むまでの流れを見直したい | [`$customer-journey`](skills/customer-journey/SKILL.md) |
| 問い合わせが少ない原因を切り分けたい | [`$hypothesis-validation`](skills/hypothesis-validation/SKILL.md) |
