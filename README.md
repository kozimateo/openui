![Facet](docs/cover.svg)

# Facet

**Let models answer with real interface, not just text.** Facet is a generative UI framework: you describe your components once, the model streams a compact UI language, and your app renders live, interactive components as the answer arrives.

## How it works

```mermaid
flowchart LR
    A["Your components"] --> B["System prompt"]
    B --> C["Model"]
    C --> D["UI stream"]
    D --> E["Renderer"]
    E --> F["Live UI"]
```

1. Define a component library, or start from the prebuilt one.
2. Generate the system prompt from that library, so the model only uses components you allow.
3. Stream the model's output into the renderer; components appear and update as tokens arrive.

## Why it's different

- **Streaming first.** The UI language renders while it is still arriving, instead of waiting for a complete JSON blob.
- **Fewer tokens.** The language is far more compact than JSON-based formats; see [`benchmarks/`](benchmarks) to reproduce the numbers.
- **Every stack.** Runtimes for React, Vue, Svelte, Angular, SwiftUI and Jetpack Compose, plus message rendering for Slack, Teams, Discord, Telegram and WhatsApp.

## Quick start

Facet's packages are published on npm under their original names:

```sh
npx @openuidev/cli@latest create --name my-genui-app
```

```sh
npm install @openuidev/react-lang @openuidev/react-ui   # React rendering + prebuilt components
npm install @openuidev/lang-core                        # framework-free parser and prompt generation
npm install @openuidev/langchain @langchain/langgraph   # LangChain / LangGraph integration
```

Package sources are in [`packages/`](packages); contribution steps are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Part of Black Star

Facet is one of the Black Star open tools, alongside [Stylebook](https://github.com/kozimateo/awesome-design-md) and [Crewhall](https://github.com/kozimateo/crewhall).

## License

MIT. Based on OpenUI; see [LICENSE](LICENSE).
