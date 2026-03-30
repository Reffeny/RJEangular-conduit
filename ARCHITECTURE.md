# Architecture Overview — Angular Conduit

## What This Application Does

Conduit is a Medium.com clone — a blogging platform where users can:

- **Browse articles** on the home feed (global or personalized "following" feed)
- **Filter by tags** — popular tags shown in a sidebar
- **Read articles** with Markdown-rendered content and comments
- **Register / log in** and maintain a profile
- **Write, edit, and delete** their own articles
- **Favorite articles** and **follow other users**
- **Manage account settings** (avatar, bio, email, password)

It connects to a shared public REST API (`https://api.realworld.show/api`) — the same backend used by all RealWorld demo apps.

---

## Project Structure

```
angular-conduit/
├── src/
│   ├── main.ts                  # Entry point — bootstraps the app
│   ├── index.html               # Single HTML shell
│   └── app/
│       ├── app.component.ts     # Root component (header + page + footer)
│       ├── app.config.ts        # App-wide configuration (HTTP, router, auth init)
│       ├── app.routes.ts        # Top-level page routes
│       │
│       ├── core/                # Shared infrastructure used across the whole app
│       │   ├── auth/            # Login state, user model, auth guard
│       │   ├── interceptors/    # HTTP middleware (base URL, JWT token, error handling)
│       │   ├── layout/          # Header and footer components
│       │   └── models/          # Shared TypeScript types (errors, loading states)
│       │
│       ├── features/            # Self-contained feature areas
│       │   ├── article/         # Articles, comments, home page, editor
│       │   ├── profile/         # User profile pages
│       │   └── settings/        # Account settings page
│       │
│       └── shared/              # Generic reusable pieces
│           ├── components/      # ListErrorsComponent (form error display)
│           └── pipes/           # DefaultImagePipe, MarkdownPipe
│
├── e2e/                         # End-to-end tests (Playwright)
├── realworld/                   # Git submodule — CSS theme and SVG assets
└── package.json
```

### Folder Purposes at a Glance

| Folder              | Purpose                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| `core/auth`         | Everything related to who is logged in: user model, login/register API calls, JWT storage, auth guard |
| `core/interceptors` | Three HTTP middleware functions that run on every API request                                         |
| `core/layout`       | The nav bar (header) and footer that appear on every page                                             |
| `features/article`  | All article-related UI: home feed, article reader, article editor, comments                           |
| `features/profile`  | Profile page showing a user's articles and favorites                                                  |
| `features/settings` | The "Edit Profile" settings page                                                                      |
| `shared`            | Small utilities used in multiple features                                                             |

---

## Key Components and Their Responsibilities

### Shell (always visible)

- **`AppComponent`** — The outermost wrapper. Renders the header, a `<router-outlet>` (where pages swap in), and the footer. Does nothing else.
- **`HeaderComponent`** — The top navigation bar. Shows different links depending on whether you are logged in, logged out, or the server is unavailable.
- **`FooterComponent`** — Static footer with the site name and copyright year.

### Pages (swap in and out via routing)

- **`HomeComponent`** — The `/` page. Shows feed tabs, article list, and popular tags sidebar.
- **`AuthComponent`** — Shared login (`/login`) and register (`/register`) page. Changes its form based on the current URL.
- **`ArticleComponent`** — The single article reader (`/article/:slug`). Renders Markdown, shows comments, and lets the author edit or delete.
- **`EditorComponent`** — The article creation and editing form (`/editor`, `/editor/:slug`).
- **`ProfileComponent`** — A user's public profile page (`/profile/:username`), containing tabs for their articles and favorites.
- **`SettingsComponent`** — Account settings form (`/settings`). Only accessible when logged in.

### Reusable Building Blocks

- **`ArticleListComponent`** — A paginated list of article cards. Used by the home page and profile tabs.
- **`ArticlePreviewComponent`** — A single article card (title, description, author, favorite button).
- **`ArticleMetaComponent`** — The author name + avatar + date header used inside article cards and on the article reader page.
- **`ArticleCommentComponent`** — A single comment, with a delete button shown only to the comment author.
- **`FavoriteButtonComponent`** — The heart/favorite button. Redirects unauthenticated users to register.
- **`FollowButtonComponent`** — The follow/unfollow button on profile pages.
- **`ListErrorsComponent`** — Displays API validation errors (e.g. "email is already taken").

---

## Routing Structure

All page components are **lazy-loaded** — the browser only downloads the code for a page when the user navigates to it.

| URL                            | Page                      | Auth Required?                           |
| ------------------------------ | ------------------------- | ---------------------------------------- |
| `/`                            | Home feed                 | No                                       |
| `/tag/:tag`                    | Home feed filtered by tag | No                                       |
| `/login`                       | Login form                | No (redirects away if already logged in) |
| `/register`                    | Register form             | No (redirects away if already logged in) |
| `/article/:slug`               | Article reader            | No                                       |
| `/editor`                      | New article form          | **Yes**                                  |
| `/editor/:slug`                | Edit existing article     | **Yes**                                  |
| `/settings`                    | Account settings          | **Yes**                                  |
| `/profile/:username`           | User profile              | No                                       |
| `/profile/:username/favorites` | User's favorited articles | No                                       |

The auth guard sends unauthenticated users to `/login` when they try to access a protected page.

---

## Services and Data Flow

### How Data Moves Through the App

```
User clicks something
  → Component calls a Service method
    → Service sends HTTP request via Angular's HttpClient
      → apiInterceptor  adds the base URL
      → tokenInterceptor  adds the JWT auth header (if logged in)
      → errorInterceptor  handles 401 errors and normalizes error shapes
        → https://api.realworld.show/api/...
      ← JSON response
    ← Service returns an Observable
  ← Component subscribes, stores result in a signal
    → Template re-renders automatically
```

### The Services

| Service           | Location                     | What It Does                                                                                  |
| ----------------- | ---------------------------- | --------------------------------------------------------------------------------------------- |
| `UserService`     | `core/auth/services/`        | Central auth state. Holds the logged-in user. Handles login, register, logout, token refresh. |
| `JwtService`      | `core/auth/services/`        | Saves and reads the JWT token from `localStorage`.                                            |
| `ArticlesService` | `features/article/services/` | CRUD for articles. Also handles favoriting/unfavoriting.                                      |
| `CommentsService` | `features/article/services/` | Load, post, and delete comments on an article.                                                |
| `TagsService`     | `features/article/services/` | Fetches the list of popular tags for the sidebar.                                             |
| `ProfileService`  | `features/profile/services/` | Load a user profile. Follow and unfollow a user.                                              |

### State Management

This app does **not** use a global state library (no NgRx, no Redux). State is kept simple:

- **`UserService`** holds global auth state using RxJS `BehaviorSubject` — any component can subscribe to know the current user.
- **Individual components** hold their own local data using Angular **signals** (`signal()`). When a signal changes, the template re-renders automatically.
- **No shared article cache** — each page fetches fresh data from the API when it loads.

---

## API Integration

### Backend

The app connects to the public **RealWorld API** at:

```
https://api.realworld.show/api
```

This is a shared demo server used by the RealWorld project. There are no environment-specific config files — the URL is hardcoded in `src/app/core/interceptors/api.interceptor.ts`.

### Authentication

The API uses **JWT (JSON Web Token)** authentication:

1. On login/register, the API returns a `token` string.
2. The token is saved to `localStorage` by `JwtService`.
3. On every subsequent request, `tokenInterceptor` reads the token and adds `Authorization: Token <jwt>` to the request header.
4. On app startup, if a saved token is found, the app calls `GET /user` to validate it and restore the session.

### Key API Endpoints Used

| Method   | Endpoint                       | Used For                          |
| -------- | ------------------------------ | --------------------------------- |
| `POST`   | `/users/login`                 | Log in                            |
| `POST`   | `/users`                       | Register                          |
| `GET`    | `/user`                        | Get current user / validate token |
| `PUT`    | `/user`                        | Update profile settings           |
| `GET`    | `/articles`                    | List articles (with filters)      |
| `GET`    | `/articles/feed`               | Personalized feed (requires auth) |
| `GET`    | `/articles/:slug`              | Get single article                |
| `POST`   | `/articles`                    | Create article                    |
| `PUT`    | `/articles/:slug`              | Update article                    |
| `DELETE` | `/articles/:slug`              | Delete article                    |
| `POST`   | `/articles/:slug/favorite`     | Favorite an article               |
| `DELETE` | `/articles/:slug/favorite`     | Unfavorite an article             |
| `GET`    | `/articles/:slug/comments`     | Get comments                      |
| `POST`   | `/articles/:slug/comments`     | Post a comment                    |
| `DELETE` | `/articles/:slug/comments/:id` | Delete a comment                  |
| `GET`    | `/profiles/:username`          | Get a user's profile              |
| `POST`   | `/profiles/:username/follow`   | Follow a user                     |
| `DELETE` | `/profiles/:username/follow`   | Unfollow a user                   |
| `GET`    | `/tags`                        | Get popular tags                  |

---

## Technical Highlights

- **Angular 21** with **standalone components** — no NgModules
- **Zoneless change detection** — the app does not use Zone.js; change detection is triggered manually via signals and `async` pipe
- **Lazy loading** — every page component is loaded on demand to keep initial bundle small
- **Signals** — Angular's new reactive primitive used for local component state throughout
- **No build-time environment files** — the API URL is hardcoded (fine for a demo app)
- **Testing**: Unit tests with [Vitest](https://vitest.dev/) + [AnalogJS](https://analogjs.org/) plugin; E2E tests with [Playwright](https://playwright.dev/)
