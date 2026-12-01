# Inside Kamil Myśliwiec's Mind: NestJS Philosophy in His Own Words

> This is the full research text. For project context, see [README.md](README.md); for the categorized source index, see [SOURCES.md](SOURCES.md).

## Methodology and Notes

- This research relies primarily on first-hand sources: an interview, articles written by Kamil himself (on Medium and Trilon), his conference slides (Speaker Deck), and his GitHub comments.
- I could not access the transcripts of the YouTube videos or the podcast episodes. Therefore, I have not included unverified timestamps. The videos are listed in Section 6 with their links.
- The Speaker Deck presentations are text-only slides without the accompanying spoken explanations. Claims stated on the slides are marked **[Direct]**; interpretations that go beyond the slides are marked **[Inference]**.
- Labels used throughout this report:
  - **[Direct]**: A statement made by Kamil or published under his name.
  - **[Design rationale]**: Kamil's explanation of why a design decision was made.
  - **[Inference]**: My interpretation of the available material.
  - **[Others]**: An opinion or criticism expressed by someone else.
- The official NestJS documentation is not attributed to Kamil, in accordance with the research criteria.

## 1. Who Is Kamil Myśliwiec?

- A Polish developer, the creator of NestJS, a Google Developer Expert, and a co-founder of Trilon. He describes Trilon as the consulting and services arm built around Nest. **[Direct]** [Angular.love interview, Part 2](https://angular.love/interview-with-kamil-mysliwiec-part-2) (August 12, 2021)
- He started Nest in late 2016 as a nighttime side project, without a clearly defined goal. He wanted to build the framework he wished he had, in the way he believed it should be built. **[Direct]** [Angular.love interview, Part 1](https://angular.love/interview-with-kamil-mysliwiec-part-1) (published August 4, 2021; answers dated June 23, 2021)
- The early prototypes were very different: they had no guards or interceptors, `@Injectable()` did not exist, and they included some Spring-inspired concepts that he quickly removed. **[Direct]** Same interview.
- He first encountered AngularJS in 2013 and says he was not enthusiastic about it. He used React more heavily before Angular 2 became stable. **[Direct]** Same interview.
- On June 3, 2025, he announced that Nest had reached five million weekly downloads. **[Direct]** [Kamil Myśliwiec on X](https://x.com/kammysliwiec)

## 2. His Engineering Philosophy: Seven Recurring Principles

### Principle 1: Provide structure without turning it into a cage

- **What he said:** One of the hardest challenges was changing his mindset from building applications to designing a library at this scale. The goal was to create a tool that improves productivity and provides structure without restricting developers. Finding the right balance between flexibility, rules, and abstraction is difficult, and choosing the wrong balance is one of the most common reasons tools fail. **[Direct]** [Angular.love interview, Part 1](https://angular.love/interview-with-kamil-mysliwiec-part-1)
- **Practical evidence:** In Nest 5, he removed several restrictions. Dependency injection became available in filters and pipes, and developers could either instantiate guards and interceptors themselves or let Nest instantiate them. The choice was theirs. **[Direct]** [Nest 5: The Official Release](https://medium.com/@kammysliwiec/nest-5-the-official-release-node-js-in-2018-1b6d3a47b104) (2018; the exact publication date is not visible on the page)
- **Why it matters:** This helps explain why Nest provides defaults while still offering ways to bypass them. **[Inference]**
- **Practical takeaway:** Use the default approach, and deviate from it only when you have a clear reason.

### Principle 2: Node.js simplicity does not necessarily survive as a codebase grows

- **What he said:** In his talk *Rethinking Enterprise Architectures with Node.js* (July 20, 2018), the slides state that simplicity is a prerequisite for reliability, that Node.js remains simple only up to a certain point, and that projects diverge according to the design decisions developers make. The slides illustrate an exponentially increasing complexity curve alongside an expected simplicity curve. **[Direct]** [Rethinking Enterprise Architectures with Node.js](https://speakerdeck.com/kamilmysliwiec/rethinking-enterprise-architectures-with-node-dot-js) (slides 13, 24, and 29–32)
- **The idea behind Nest:** He described the goal as “to make the Node.js platform friendly for demanding and reliable systems,” while keeping the framework simple and fully featured. He said this goal continued to guide him. **[Direct]** Nest 5 article linked above.
- **Why it matters:** Nest is not necessarily a rejection of Node.js simplicity. It is an answer to the point at which that simplicity stops being enough. **[Inference]**

### Principle 3: Separate responsibilities and reduce coupling

- **What the slides say (2018):** Middleware can end up carrying many different responsibilities, including error handling, access control, validation, side effects, and mutation. Treating all of these concerns as if they were the same kind of operation is misleading; they should be separated. The slides then discuss decoupling modules through a Facade, organizing code by feature, and separating the transfer layer from the domain layer. **[Direct]** Same talk (slides 34–58).
- **Interpretation:** Guards, interceptors, pipes, and filters can be understood as that separation of concerns, with each responsibility given its own abstraction. **[Inference]**
- **Practical takeaway:** Do not put validation, authentication, and logging in the same place merely because it works.

### Principle 4: Reuse familiar concepts and reduce cognitive overhead

- **What he said:** He noticed that many concepts are similar across technologies but are given different names. This makes developers spend time memorizing APIs instead of understanding the underlying concepts. Nest therefore uses terminology and ideas familiar to Angular developers, reducing cognitive overhead when working across frontend and backend systems. **[Direct]** 2021 interview.
- **Important clarification:** In the Nest 5 announcement, he said Nest was not a framework specifically for Angular developers. He had borrowed a design approach suited to scalable systems, and wanted the framework to be approachable to developers coming from other languages as well. **[Direct]** Nest 5 article.

### Principle 5: Platform independence and performance awareness

- **Nest 5:** Nest was decoupled from the HTTP library. Express remained the default, but any library implementing the required interface could be used. He also claimed that `FastifyAdapter` could handle around 70% more requests per second than `ExpressAdapter`. This is his claim; I have not independently verified the benchmark. **[Direct]** Nest 5 article.
- **Nest 6 (2019, inferred from the phrase “last year, 2018”):** Platform-specific functionality was moved into packages such as `@nestjs/platform-express` so applications would ship only the code they needed. He described Nest as platform-agnostic, suitable for web applications, CLI tools, and job queues. He also explained that the default singleton scope uses less memory and provides better performance, while Request and Transient scopes support cases such as per-request caching and multi-tenancy. **[Design rationale]** [Announcing NestJS 6](https://medium.com/@kammysliwiec/announcing-nestjs-6-whats-new-38959d94221f)
- **Nest 9 (July 2022):** Durable providers address cases where providers depend on a property that can be used to group requests, such as a tenant. In those cases, Nest does not need to rebuild a DI sub-tree for every request. **[Design rationale]** [NestJS 9 is now available](https://trilon.io/blog/nestjs-9-is-now-available)

### Principle 6: Developer experience can matter more than strict adherence to a standard

- **What he said (issue #10959, January 27, 2023):** Moving to the proposed JavaScript decorators would “drastically degrade DX” because they did not support parameter-based decorators together with `emitDecoratorMetadata`. **[Direct]** [nestjs/nest issue #10959](https://github.com/nestjs/nest/issues/10959)
- **An earlier example of the same priority (issue #13, April 11, 2017):** With TypeScript, Nest should infer dependencies from their types alone, without requiring `@Inject()`. **[Direct]** [nestjs/nest issue #13](https://github.com/nestjs/nest/issues/13)

### Principle 7: Evolve without forcing users to migrate

- **ESM:** In the Nest 12 release PR, he described `require(esm)` as “the missing piece that made the move to ESM practical,” saying that without it the migration would not make sense. **[Direct]** [Nest v12 release PR #16391](https://github.com/nestjs/nest/pull/16391) (his comment dated February 19, 2026)
- **In the announcement (August 28, 2026):** Moving to ESM is optional for application code. The `nest upgrade` command does not convert an application, and CommonJS remains supported alongside Jest and ESLint. **[Direct]** [NestJS v12 Is Now Available](https://trilon.io/blog/nestjs-12-is-now-available)
- **TypeScript compiler:** In the same PR, he said that `tsc` would remain the default compiler. **[Direct]**
- **v11 (January 2025):** A legacy route path converter was added to reduce breaking changes when moving to Express 5 and Fastify 5. **[Direct]** [NestJS release history](https://github.com/nestjs/nest/releases)

## 3. Why Was NestJS Designed This Way?

- **A layer on top of Node.js:** According to the Nest 5 article, lightweight HTTP libraries are excellent, but an additional layer on top of them can help developers build scalable products. **[Design rationale]**
- **Modules and dependency injection:** The module definition is very similar to Angular's. **[Direct, Nest 5]** In his talk *DI in Nest and Angular* (January 11, 2019, probably at ngAtlanta, based on the PDF filename), he compared the two injection systems: injector trees in Angular versus injectors associated with modules and a global scope in Nest. The slides do not explicitly state why he chose Nest's approach. **[Direct, slides]** [DI in Nest and Angular: Intersection and Mismatch](https://speakerdeck.com/kamilmysliwiec/dependency-injection-in-nest-and-angular-intersection-and-mismatch) (slides 47–62)
- **Decorators and metadata:** In *Diving Into Design Metadata* (October 20, 2019), he explains that TypeScript emits `design:paramtypes`, which can be read through `Reflect.getMetadata`, allowing the container to resolve dependencies automatically. Pipes can also inspect a DTO's type and validate it. The slides additionally demonstrate generating a YAML schema from a class decorated with `@Property`. **[Direct, slides]** Connecting this example to Swagger is my inference. [Diving Into Design Metadata with NestJS](https://speakerdeck.com/kamilmysliwiec/diving-into-design-metadata-with-nestjs)
- **The limitations of the mechanism, which he also demonstrated:** Interfaces become `Object` at runtime, generics are erased, circular dependencies can result in `undefined` and require `forwardRef()`, and the return type of an async function appears as `Promise`. He proposed TypeScript plugins as a possible solution. **[Direct, slides]** Same presentation (slides 37–87).
- **Request lifecycle:** Nest 5 made it possible to access arguments through `ExecutionContext` or `ArgumentsHost`, depending on the execution context, including in services that do not fit the usual request-response model. **[Design rationale]** Nest 5 article.
- **Microservices:** Nest 6 introduced events because all transporters had previously followed a request-response model with acknowledgements. That was unnecessary overhead for developers who only wanted to publish an event. **[Design rationale]** Nest 6 article.
- **Dynamic modules and lifecycle hooks:** I did not find an explanation from Kamil for why these were designed as they are. Nest 9 introduced a configurable module builder with `MODULE_OPTIONS_TOKEN`, and Nest 12 changed the order of hooks according to the hierarchy. These describe features, not his design philosophy.
- **Testing:** In v12, `@nestjs/testing` remains agnostic about the test runner. **[Direct]** v12 article. In his authentication article, policies are ordinary classes and can be tested by calling their methods. **[Direct]**

## 4. His Views on Backend Engineering

- **Abstraction versus simplicity:** He identifies finding the right balance as one of the hardest challenges (2021 interview). I found no broader, explicit statement from him on this subject.
- **Opinionated versus flexible:** Nest 5 included a section titled “Less opinionated.” However, the new authentication packages (November 18, 2026) are strict: every route requires an authenticated user by default, authorization is deny-by-default, and only the literal value `true` grants access. **[Direct]** [Authentication and Authorization in NestJS](https://trilon.io/blog/introducing-nestjs-authentication-and-authorization). **[Inference]** This suggests flexibility in application structure, combined with strict security defaults.
- **Convention versus configuration:** I found no verified statement from him using this framing.
- **Maintainability and scalability:** His stated reason for creating the new authentication packages was that authentication is one of the most frequently rewritten pieces of code. Projects repeatedly combine Passport, JWT handling, and role checks copied across many controllers. His approach puts policies in one file per resource. **[Direct]** Same article.
- **Performance and overhead:** See Principle 5. I have not used the approximately 5% figure found in the scopes documentation because it is not attributed to him.
- **TypeScript:** Slides 67–70 of his 2018 talk contain the phrase “Types are priceless,” followed by the question “Trade-off?” and then “TypeScript.” This suggests that he values types while acknowledging that there is a trade-off, but the slides do not explain the trade-off in detail. **[Direct, slides]**
- **Enterprise software:** He describes Nest as enterprise-grade in the Nest 6, 9, 11, and 12 announcements. However, slide 74 of his 2018 talk describes Clean Architecture as boilerplate and theoretical design, and says it is not developer-friendly. Slides 76–82 then state: “We are not another framework,” “We are the opposite,” low entry barrier, fully featured, reactive, and compatible. **[Direct, slides]** **[Inference]** He appears to present Nest as a way to gain the benefits of layers and modules with less ceremony.
- **Microservices:** Nest 5 included a complete rewrite of the microservices package, with gRPC and new transporters. Nest 6 added events. **[Direct]**
- **CQRS:** I found no documented personal opinion from him on CQRS. His *Taming Reactive Node.js* talk covers event-driven architecture, CQRS, Event Sourcing, and how to use them. Slide 36 is titled “Stream-oriented architecture.” [Taming Reactive Node.js](https://speakerdeck.com/kamilmysliwiec/taming-reactive-node-dot-js-stream-oriented-architecture-with-nest)
- **GraphQL:** One documented design rationale concerns type duplication. Nest 6 supported defining a schema with decorators through `type-graphql`, alongside SDL, leaving the choice to the developer. **[Design rationale]** Nest 6 article.
- **WebSockets:** I found no documented opinion. v12 added request-scoped gateways, but that is a feature description rather than an explanation of his philosophy. **[Direct, feature description]**
- **Platform adapters:** See Principle 5. The question “Why isn't Fastify the default?” was raised in the Nest 12 release PR, but I did not find a response from him.
- **Monorepos and the CLI:** The CLI is built on Angular Schematics, and the `generate` command can update application code automatically, for example by adding a service to a module's providers. Nest 6 added `nest g lib` to make monorepos and modularization easier. In v12, Rspack became the default for monorepos. **[Direct]**

## 5. Controversial Decisions and How His Position Has Evolved

- **Legacy decorators:** He defended them on developer-experience grounds (Principle 6). **Criticism [Others]:** A ByteIota commenter argues that developers have to write types manually because Nest still uses legacy decorators. [ByteIota: NestJS v12 preview](https://byteiota.com/nestjs-v12-preview-esm-vitest-and-the-end-of-class-validator/)
- **Request scope:** It was introduced in Nest 6, after providers had previously been singleton-only. Durable providers followed in Nest 9. **[Inference]** This may be read as an acknowledgement of the cost of request scope.
- **Standard Schema and class-validator:** In the v12 announcement, he clarified that Standard Schema is not a replacement for `class-validator`; the documentation still recommends `class-validator` by default. **[Direct]**
- **Rust tooling and Rspack:** Some users commented on the v12 PR that they did not want Rust-based tools and that `tsc` was sufficient. He responded that `tsc` would remain the default. **[Others, followed by Direct]**
- **`@nestjs/observe` and `nest deploy`:** InfoQ reported criticism from Scout Monitoring that the SDK is tied to NestJS and could create framework-level vendor lock-in, and that `nest deploy` points toward official services. I did not find a response from Kamil. **[Others]** [InfoQ: NestJS 12 observability and reactions](https://www.infoq.com/news/2026/10/nestjs-12-observability/)
- **Things he acknowledged:** Nest 4 documentation was weak and incomplete, its examples were small and inconsistent, and dependency injection did not work in filters and pipes. These issues were addressed in Nest 5. **[Direct]** He also chose Angular for a beta version of a project and later said this may not have been the wisest decision because of the frequency of breaking changes. **[Direct, 2021 interview]**
- **A changing direction:** His 2018 talk describes Node.js as leaving most decisions to developers while providing a small set of core capabilities. [JSCamp 2018 speaker profile](https://jscamp.tech/2018/speakers/kamil-mysliwiec/) By 2026, the ecosystem included official packages for authentication, authorization, resilience, locks, workflows, webhooks, and outbox patterns (these are titles listed on [Trilon blog](https://trilon.io/blog); I read only the authentication article). **[Inference]** Nest may be moving from a framework that provides structure toward a platform that also supplies ready-made infrastructure.
- **His view of the future:** In 2021, he discussed v8 features such as versioning, lazy-loaded modules, and improved serverless separation, as well as Nest's growing popularity. In v12, the project introduced ESM, Standard Schema, Observe, and a new website. I did not find a more far-reaching statement of his future vision.

## 6. Prioritized Reading and Watch List

1. **Rethinking Enterprise Architectures with Node.js** (slides, July 20, 2018). [Rethinking Enterprise Architectures with Node.js](https://speakerdeck.com/kamilmysliwiec/rethinking-enterprise-architectures-with-node-dot-js). Read slides 11–58 and 66–82. They help explain why Nest was created and how he thinks about architectural layers. This is the most important source for the central research question.
2. **Angular.love Interview, Part 1** (August 4, 2021). [Angular.love interview, Part 1](https://angular.love/interview-with-kamil-mysliwiec-part-1). Read the entire interview. It is the strongest source on the challenges he faced and the balance between flexibility and rules.
3. **Nest 5: The Official Release** (Medium, 2018). [Nest 5: The Official Release](https://medium.com/@kammysliwiec/nest-5-the-official-release-node-js-in-2018-1b6d3a47b104). Read the sections “Less opinionated,” “Angular-style consistency,” and “New documentation.” It includes his acknowledgements of earlier shortcomings.
4. **NestJS v12 and PR #16391** (February and August 2026). [Nest v12 release PR #16391](https://github.com/nestjs/nest/pull/16391) and [NestJS v12 Is Now Available](https://trilon.io/blog/nestjs-12-is-now-available). These illustrate how he approaches major technical changes without forcing users to break their existing applications.
5. **Authentication and Authorization in NestJS** (November 18, 2026). [Authentication and Authorization in NestJS](https://trilon.io/blog/introducing-nestjs-authentication-and-authorization). Read “Why new auth packages?” followed by “Policies, not role checks.” It is a current example of the deny-by-default philosophy.
6. **DI in Nest and Angular** (slides, January 11, 2019), followed by **Diving Into Design Metadata** (slides, October 20, 2019). Links are in Section 3. These are the closest sources to an explanation of Nest's internals.
7. **Announcing NestJS 6** (Medium, 2019). [Announcing NestJS 6](https://medium.com/@kammysliwiec/announcing-nestjs-6-whats-new-38959d94221f). Read the sections on injection scopes, platforms, and events.
8. **Videos whose content and timestamps I could not independently verify:**
   - *Building a platform: NestJS from the ground up*, jsPoland 2018 (26:21): [Building a platform — NestJS from the ground up, jsPoland 2018](https://www.youtube.com/watch?v=f0qzBkAQ3mk)
   - *Revealing framework fundamentals: NestJS behind the curtain*, HolyJS 2018: [Revealing framework fundamentals — NestJS behind the curtain, HolyJS 2018](https://www.youtube.com/watch?v=jo-1EUxMmxc)
   - *Taming reactive Node.js*: [Taming reactive Node.js](https://www.youtube.com/watch?v=c8hvW14VdkY)
   - *Introduction to NestJS Devtools with Kamil Mysliwiec* (approximately 2023): [Introduction to NestJS Devtools with Kamil Mysliwiec](https://www.youtube.com/watch?v=uEhDafXA2h4)

## 7. What a Mid-Level Backend Engineer Can Learn from Him

- **Let architecture serve the problem:** Nest provides defaults but leaves ways to step outside them (Principle 1). Do not defend an architectural structure that does not serve your use case.
- **Separate concerns by responsibility:** Guards, pipes, interceptors, and filters are not merely cosmetic divisions. They respond to the problem of middleware carrying too many responsibilities (Principle 3).
- **Clean and Hexagonal Architecture are not free:** Kamil himself described Clean Architecture in 2018 as boilerplate. That does not mean you should avoid it. It means you should understand its cost and compare it with modules, facades, and feature-based organization before adding more layers. If you are learning Hexagonal Architecture, for example, do not create ten interfaces for a service that is never going to change.
- **Understand metadata:** The fact that interfaces cannot be injected directly and that circular dependencies can produce `undefined` are limitations of the underlying metadata mechanism, which he explained in his slides. Use injection tokens where runtime type information is unavailable, and treat circular dependencies as a reason to review the design before reaching for `forwardRef()`. **[The final recommendation is my inference.]**
- **Account for the cost of request scope:** A request-scoped provider affects the scope of every provider that depends on it. In multi-tenant systems, consider durable providers, introduced in v9 to group requests by tenant.
- **Make security the default:** The deny-by-default approach and testable policies shown in his authentication article can be applied even if you do not use his packages. If you build your own authentication module, consider the questions raised in “Why new auth packages?”: Are cookies `HttpOnly` and `Secure`? Is the token stored as a hash? Does the forgot-password response reveal whether an account exists?
- **Evolve without breaking users:** His approach to ESM, Express 5, and TypeScript is to make migration optional, provide migration tooling, and preserve compatibility with existing setups. Apply the same thinking to APIs you publish within your team.
- **Do not attribute to the framework what its creator has not said:** Many ideas presented as Nest philosophy in tutorials actually come from the documentation, not from Kamil's own statements. Always ask: is this a design decision, or simply a feature?

## 8. Source Index

### Articles and Announcements by Kamil

- Nest 5 (2018): [Nest 5: The Official Release](https://medium.com/@kammysliwiec/nest-5-the-official-release-node-js-in-2018-1b6d3a47b104)
- Nest 6 (2019): [Announcing NestJS 6](https://medium.com/@kammysliwiec/announcing-nestjs-6-whats-new-38959d94221f)
- Nest 9 (July 2022): [NestJS 9 is now available](https://trilon.io/blog/nestjs-9-is-now-available)
- NestJS v12 Is Coming (July 7, 2026): [NestJS v12 Is Coming](https://trilon.io/blog/nestjs-12-is-coming) (not read in full)
- NestJS v12 Is Now Available (August 28, 2026): [NestJS v12 Is Now Available](https://trilon.io/blog/nestjs-12-is-now-available)
- Authentication and Authorization in NestJS (November 18, 2026): [Authentication and Authorization in NestJS](https://trilon.io/blog/introducing-nestjs-authentication-and-authorization)
- Trilon blog index (resilience and locks dated October 1, 2026; workflows, webhooks, and outbox dated November 18, 2026; titles only): [Trilon blog](https://trilon.io/blog)
- Nest 10 and Nest 11: I did not read their original announcements; I found only secondary summaries and the release history.

### Talks and Slides

- Rethinking Enterprise Architectures with Node.js: [Rethinking Enterprise Architectures with Node.js](https://speakerdeck.com/kamilmysliwiec/rethinking-enterprise-architectures-with-node-dot-js)
- DI in Nest and Angular: Intersection and Mismatch: [DI in Nest and Angular: Intersection and Mismatch](https://speakerdeck.com/kamilmysliwiec/dependency-injection-in-nest-and-angular-intersection-and-mismatch)
- Diving Into Design Metadata with NestJS: [Diving Into Design Metadata with NestJS](https://speakerdeck.com/kamilmysliwiec/diving-into-design-metadata-with-nestjs)
- Taming Reactive Node.js: [Taming Reactive Node.js](https://speakerdeck.com/kamilmysliwiec/taming-reactive-node-dot-js-stream-oriented-architecture-with-nest)
- Productivity Revolution: Angular Principles in Node: available on the same Speaker Deck account; not opened.
- Demystifying Dependency Injection: Angular vs NestJS (NG-DE 2019, Berlin): mentioned on [Trilon team](https://trilon.io/team); I could not find a direct link.
- Videos listed in Section 6, and the JSCamp 2018 talk summary: [JSCamp 2018 speaker profile](https://jscamp.tech/2018/speakers/kamil-mysliwiec/)

### Interviews and Podcasts

- Angular.love, Part 1: [Angular.love interview, Part 1](https://angular.love/interview-with-kamil-mysliwiec-part-1)
- Angular.love, Part 2 (mostly personal topics): [Angular.love interview, Part 2](https://angular.love/interview-with-kamil-mysliwiec-part-2)
- JavaScript Jabber: *NestJS with Kamil Myśliwiec*, listed at [Awesome NestJS podcasts](https://awesome-nestjs.com/resources/podcasts.html); I could not access the episode or its transcript.

### GitHub

- v12 release PR: [Nest v12 release PR #16391](https://github.com/nestjs/nest/pull/16391)
- Issue #10959 (decorators): [nestjs/nest issue #10959](https://github.com/nestjs/nest/issues/10959)
- Issue #13 (dependency inference from types): [nestjs/nest issue #13](https://github.com/nestjs/nest/issues/13)
- Discussion about esbuild and `emitDecoratorMetadata`: [nest-cli issue #731](https://github.com/nestjs/nest-cli/issues/731)
- Release history: [NestJS release history](https://github.com/nestjs/nest/releases)

### Secondary Sources (Context Only)

- InfoQ, v12 roadmap (April 2026): [InfoQ: NestJS 12 roadmap](https://www.infoq.com/news/2026/04/nestjs-12-roadmap-esm/)
- InfoQ, v12 release and reactions (October 19, 2026): [InfoQ: NestJS 12 observability and reactions](https://www.infoq.com/news/2026/10/nestjs-12-observability/)
- ByteIota, v12 preview: [ByteIota: NestJS v12 preview](https://byteiota.com/nestjs-v12-preview-esm-vitest-and-the-end-of-class-validator/)

### Topics for Which I Found No Verified Statement from Kamil

His opinion on CQRS and WebSockets; convention over configuration; the design rationale behind dynamic modules and lifecycle hooks; why Express remains the default; and what he would do differently if he were rebuilding NestJS from scratch.

## 9. Verification notes and questionable claims

These points are collected here so that the limits of the research are visible in one place. They do not add new claims; they record caveats that are already stated in the relevant sections above.

- The statement that Nest reached five million weekly downloads on June 3, 2025 is linked to [Kamil Myśliwiec on X](https://x.com/kammysliwiec), which is his profile rather than a permalink to a specific post. The date and figure are reproduced as stated in the research; the individual post was not independently located here.
- The claim that `FastifyAdapter` could handle about 70% more requests per second than `ExpressAdapter` comes from [Nest 5: The Official Release](https://medium.com/@kammysliwiec/nest-5-the-official-release-node-js-in-2018-1b6d3a47b104). It is Kamil's claim and was not independently benchmarked for this research.
- The approximately 5% overhead figure found in the injection-scopes documentation was deliberately not used, because it is not attributed to Kamil.
- Several sources are recorded as gaps rather than used as evidence: the Nest 10 and Nest 11 announcements were not read in the original, [NestJS v12 Is Coming](https://trilon.io/blog/nestjs-12-is-coming) was not read in full, "Productivity Revolution" was not opened, a direct link to the NG-DE 2019 talk was not found, and the YouTube videos and podcast episodes could not be checked against transcripts. No timestamps were invented for them.
- Dates and titles are reproduced as they appear in the cited sources. Where a page did not show an exact publication date, as with the Nest 5 article, the research says so explicitly.
