# Sunil Patel

I’m a Computer Engineering student at Government Engineering College, Modasa. I build web apps and developer tools with JavaScript, TypeScript and Node.js. I also practice algorithms in C++.

[LinkedIn](https://www.linkedin.com/in/patel-sunil-n/) · [Codeforces](https://codeforces.com/profile/sunilnaginbhai) · [C++ solutions](https://github.com/sunilnaginbhai/DSA)

## Selected projects

| Project | What it does | Where to start |
| --- | --- | --- |
| [CartoGraph](https://github.com/sunilnaginbhai/cartoGraph) | Maps imports in JavaScript and TypeScript repositories so developers can trace dependencies. | [Source parser](https://github.com/sunilnaginbhai/cartoGraph/blob/main/parser/parser.ts) |
| [KYRIX](https://github.com/sunilnaginbhai/KYRIX) | Turns study materials and available time into a weekly plan. Students can also build a schedule without an AI provider. | [Study flow test](https://github.com/sunilnaginbhai/KYRIX/blob/main/tests/study-flow.cjs) |
| [SignalForge AI](https://github.com/sunilnaginbhai/SignalForge-AI) | Checks research claims against source passages and limits historical analysis to a chosen date. | [Citation checks](https://github.com/sunilnaginbhai/SignalForge-AI/blob/main/server/src/citations/citations.ts) |
| [Zevyq](https://github.com/sunilnaginbhai/Zevyq) | Organizes AI conversations by project and streams replies as they arrive. | [Conversation tests](https://github.com/sunilnaginbhai/Zevyq/blob/main/backend/test/conversation.test.js) |
| [Puls AI CLI](https://github.com/sunilnaginbhai/puls-Ai-Agent-CLI-) | A local-first coding assistant with a LangGraph agent, streamed terminal responses, multi-provider support, and approval-based workspace file changes. | [Permission tests](https://github.com/sunilnaginbhai/puls-Ai-Agent-CLI-/blob/main/tests/unit/permission-prompt.test.js) |

## How KYRIX handles partial responses

In KYRIX, a study plan can arrive in pieces. A network chunk might end halfway through a quoted string, and a brace inside that string can look like the end of an object. The [stream reader](https://github.com/sunilnaginbhai/KYRIX/blob/main/backend/src/records.js) tracks quotes, escapes and nesting across chunks. It emits each complete object and reports an error if the stream ends midway through one.

## Writing

[What I learned about access tokens and refresh tokens](https://medium.com/@sunilnaginbhai/access-tokens-and-refresh-tokens-what-i-learned-about-authentication-6dc64fba584f)

Aspire Leaders Program alumnus, 2026
