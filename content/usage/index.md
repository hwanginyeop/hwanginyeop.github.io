---
title: "USAGE"
hideMeta: true
ShowToc: false
ShowBreadCrumbs: false
build:
  list: never
---

{{< usage "Draw.io" "https://github.com/hwanginyeop/hwanginyeop.github.io/commit/04dafdd1c64d747a274a93bfef845e22fbedd0a1" >}}

```go-html-template
{{</* drawio src="/diagrams/sample.drawio" width="320" */>}}
```

<!-- example -->
{{< drawio src="/diagrams/sample.drawio" width="320" >}}
{{< /usage >}}

{{< usage "KaTeX" "https://github.com/hwanginyeop/hwanginyeop.github.io/commit/254eed600e7b7bbe9d58a5b32adc7169a7b95fb0" >}}

```latex
$$\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i$$
```

<!-- example -->
$$\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i$$
{{< /usage >}}

## Bit (ChatGPT Dot)

Bit(비트)는 OpenAI의 [ChatGPT Dot](https://learn.chatgpt.com/docs/dots) 기반으로 맞춤 설정한 개인 AI 비서입니다. 이 블로그에서는 기술·산업 주요 속보의 모니터링, 출처 확인 및 NEWS 자동 게시와 블로그 운영 작업에 활용하고 있습니다.

변경 사항은 GitHub PR과 필요에 따른 ChatGPT Sites 비공개 미리보기로 검토합니다. 승인된 변경은 GitHub Actions에서 Hugo를 빌드하여 GitHub Pages에 배포합니다.

{{< drawio src="/diagrams/bit-architecture.drawio" width="1480" >}}
