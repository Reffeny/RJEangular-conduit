# Migration Plan — Angular Conduit

This document describes a recommended order for migrating this Angular application to another framework (e.g. React, Vue, or a newer Angular architecture). It is written for someone without deep Angular knowledge.

---

## Overview

The app has 3 layers to migrate:

1. **Infrastructure** — HTTP setup, auth state, JWT storage (no visible UI)
2. **Shared building blocks** — Small reusable components, pipes, directives used everywhere
3. **Feature pages** — The actual pages users see

Migrating in this order avoids "migrating a page before the tools it depends on exist."

---

## Recommended Migration Order

### Phase 1 — Infrastructure (no UI, no dependencies)

These have no UI and depend on nothing else in the app. Migrate these first so everything else can build on them.

| #   | Item                    | File                                     | Why First                                                                   |
| --- | ----------------------- | ---------------------------------------- | --------------------------------------------------------------------------- |
| 1   | **JwtService**          | `core/auth/services/jwt.service.ts`      | Pure localStorage wrapper. Zero dependencies.                               |
| 2   | **API base URL config** | `core/interceptors/api.interceptor.ts`   | One line: the backend URL. Set this up in your new framework's HTTP client. |
| 3   | **Token interceptor**   | `core/interceptors/token.interceptor.ts` | Adds the JWT header to every request. Needs JwtService.                     |
| 4   | **Error interceptor**   | `core/interceptors/error.interceptor.ts` | Handles 401 errors globally. Needs UserService (set up a stub first).       |
| 5   | **UserService**         | `core/auth/services/user.service.ts`     | Central auth state (who is logged in). All features depend on this.         |

> **Tip**: In most frameworks, interceptors become middleware or request wrapper functions. `JwtService` becomes a simple helper module. `UserService` becomes a global auth store/context.

---

### Phase 2 — Shared Utilities (small, reusable, no page logic)

These are used by multiple features. Migrate them before the features.

| #   | Item                    | File                                         | Notes                                                                                              |
| --- | ----------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 6   | **DefaultImagePipe**    | `shared/pipes/default-image.pipe.ts`         | A 3-line helper function. Trivial to migrate.                                                      |
| 7   | **MarkdownPipe**        | `shared/pipes/markdown.pipe.ts`              | Uses the `marked` library (keep the same npm package). Sanitization logic may differ by framework. |
| 8   | **ListErrorsComponent** | `shared/components/list-errors.component.ts` | Pure display component. No external deps. Easy to rewrite.                                         |

---

### Phase 3 — Layout Shell (visible on every page)

| #   | Item                | File                              | Notes                                                      |
| --- | ------------------- | --------------------------------- | ---------------------------------------------------------- |
| 9   | **FooterComponent** | `core/layout/footer.component.ts` | Static HTML. No logic.                                     |
| 10  | **HeaderComponent** | `core/layout/header.component.ts` | Reads auth state from UserService. Needs Phase 1 done.     |
| 11  | **AppComponent**    | `app.component.ts`                | The root shell. Just composes header + page slot + footer. |

---

### Phase 4 — Shared Article Components (used by multiple feature pages)

These are reusable blocks used by both the home page and the profile page. Migrate before the pages that use them.

| #   | Item                        | File                                                       | Depends On                                                     |
| --- | --------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------- |
| 12  | **ArticleMetaComponent**    | `features/article/components/article-meta.component.ts`    | DefaultImagePipe                                               |
| 13  | **FavoriteButtonComponent** | `features/article/components/favorite-button.component.ts` | ArticlesService, UserService                                   |
| 14  | **ArticlePreviewComponent** | `features/article/components/article-preview.component.ts` | ArticleMetaComponent, FavoriteButtonComponent, ArticlesService |
| 15  | **ArticleCommentComponent** | `features/article/components/article-comment.component.ts` | UserService, DefaultImagePipe                                  |
| 16  | **ArticleListComponent**    | `features/article/components/article-list.component.ts`    | ArticlesService, ArticlePreviewComponent                       |

> Before migrating these, you'll also need to migrate the services they call:
>
> - **ArticlesService** (`features/article/services/articles.service.ts`)
> - **CommentsService** (`features/article/services/comments.service.ts`)
> - **TagsService** (`features/article/services/tags.service.ts`)

---

### Phase 5 — Feature Pages (one at a time)

Migrate pages in order of increasing complexity.

| #   | Page                 | File                                                             | Depends On                                                                                                           | Complexity |
| --- | -------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------- |
| 17  | **Login / Register** | `core/auth/auth.component.ts`                                    | UserService, ListErrorsComponent                                                                                     | Low        |
| 18  | **Settings**         | `features/settings/settings.component.ts`                        | UserService, ListErrorsComponent                                                                                     | Low        |
| 19  | **Home**             | `features/article/pages/home/home.component.ts`                  | ArticleListComponent, TagsService                                                                                    | Medium     |
| 20  | **Article Reader**   | `features/article/pages/article/article.component.ts`            | ArticlesService, CommentsService, MarkdownPipe, ArticleMetaComponent, FavoriteButtonComponent, FollowButtonComponent | High       |
| 21  | **Article Editor**   | `features/article/pages/editor/editor.component.ts`              | ArticlesService, ListErrorsComponent                                                                                 | Medium     |
| 22  | **Profile**          | `features/profile/pages/profile/profile.component.ts` + sub-tabs | ProfileService, ArticleListComponent, FollowButtonComponent                                                          | Medium     |

---

## Dependency Map

This shows what each major piece depends on (read: "X needs Y to work").

```
ArticleListComponent
  └── ArticlesService
  └── ArticlePreviewComponent
        └── ArticleMetaComponent
              └── DefaultImagePipe
        └── FavoriteButtonComponent
              └── ArticlesService
              └── UserService

ArticleComponent (page)
  └── ArticlesService
  └── CommentsService
  └── MarkdownPipe
  └── ArticleMetaComponent
  └── ArticleCommentComponent
        └── UserService
        └── DefaultImagePipe
  └── FavoriteButtonComponent
  └── FollowButtonComponent
        └── ProfileService
        └── UserService

HomeComponent (page)
  └── ArticleListComponent (see above)
  └── TagsService
  └── UserService

ProfileComponent (page)
  └── ProfileService
  └── UserService
  └── FollowButtonComponent
  └── ArticleListComponent (see above)

AuthComponent / SettingsComponent / EditorComponent
  └── UserService
  └── ListErrorsComponent
```

---

## Potential Challenges

### 1. No Zone.js — Signals-based Reactivity

Angular in this app uses **signals** for reactivity (a feature unique to modern Angular). In another framework:

- Signals become React `useState`/`useSignal`, Vue `ref()`, or Svelte stores.
- The `async` pipe (used with Observables in templates) needs to be replaced with the target framework's async data binding.

### 2. RxJS Observables

The services return **RxJS Observables** (`Observable<T>`) rather than Promises. In most other frameworks you'll want to convert these to Promises (`firstValueFrom()`) or use the framework's async model directly. The logic inside each method can stay the same.

### 3. HTTP Interceptors

Angular has a built-in interceptor pipeline. In other frameworks:

- **React/Vue**: Use an `axios` instance with interceptors, or a custom `fetch` wrapper.
- The three interceptors (base URL, token, error handling) map naturally to axios request/response interceptors.

### 4. Lazy Loading / Code Splitting

All pages are lazy-loaded. In other frameworks:

- **React**: Use `React.lazy()` + `Suspense`
- **Vue**: Use `defineAsyncComponent()` or route-level lazy loading
- **Next.js / Nuxt**: File-based routing handles this automatically

### 5. The `MarkdownPipe` and XSS Safety

The app sanitizes Markdown HTML to prevent XSS attacks. Make sure your replacement:

- Continues using `marked` (or equivalent) for Markdown parsing
- Uses the target framework's equivalent of `DomSanitizer` — e.g., React `dangerouslySetInnerHTML` (use carefully), Vue `v-html` (sanitize first), or a library like `dompurify`

### 6. Auth State at Startup

On app boot, if a JWT is found in `localStorage`, the app calls `GET /user` to validate it before rendering. You'll need to replicate this initialization logic in your new framework's app entry point (e.g., in a React `useEffect` at the root, or a Vue app plugin).

### 7. Routing Guards

The `requireAuth` guard blocks access to protected pages and redirects to `/login`. In other frameworks:

- **React Router**: `loader` functions or `<Navigate>` in a wrapper component
- **Vue Router**: `beforeEach` navigation guards
- **Next.js**: Middleware or `getServerSideProps` redirects

### 8. Optimistic UI Updates

`ArticlePreviewComponent` updates the favorite count locally without waiting for the API (optimistic update). This pattern works the same in any framework — just update local state immediately and roll back on error.

---

## Quick-Start: Smallest Possible Working Migration

If you want to get something on screen quickly, migrate in this minimal order:

1. JwtService + UserService (auth state)
2. HTTP client setup (base URL + token header)
3. HeaderComponent + FooterComponent (layout shell)
4. AuthComponent (login/register — lets users log in)
5. ArticlesService + ArticlePreviewComponent + ArticleListComponent
6. HomeComponent (now you have a working home feed)

That gives you a functional app with login and home feed. Add the remaining pages one at a time.
