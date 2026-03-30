# Component Reference — Angular Conduit

All components are **standalone** (no NgModules). Most page components are lazy-loaded via the router.

---

## Core — Layout

### HeaderComponent

- **File**: `src/app/core/layout/header.component.ts`
- **What it does**: The top navigation bar shown on every page. Displays different navigation links depending on whether the user is logged in, logged out, or if the server is unavailable.
- **Key dependencies**: `UserService` (auth state), `RouterLink`, `AsyncPipe`

### FooterComponent

- **File**: `src/app/core/layout/footer.component.ts`
- **What it does**: A static footer with the site name, tagline, and copyright year.
- **Key dependencies**: `DatePipe`

---

## Core — Auth

### AuthComponent

- **File**: `src/app/core/auth/auth.component.ts`
- **What it does**: Handles both the Login (`/login`) and Register (`/register`) pages in one component. It reads the current URL to decide which mode to show, dynamically adding a `username` field for registration. On success, redirects to the home page.
- **Key dependencies**: `UserService`, `ReactiveFormsModule`, `Router`, `ListErrorsComponent`

---

## Core — App Shell

### AppComponent

- **File**: `src/app/app.component.ts`
- **What it does**: The root wrapper component. Its only job is to render the header, the router outlet (where page components appear), and the footer.
- **Key dependencies**: `HeaderComponent`, `FooterComponent`, `RouterOutlet`

---

## Features — Article

### HomeComponent

- **File**: `src/app/features/article/pages/home/home.component.ts`
- **What it does**: The main home page (`/` and `/tag/:tag`). Shows feed tabs (Your Feed / Global Feed / active tag), a paginated article list, and a popular tags sidebar. Reads URL parameters to decide which feed and page to show.
- **Key dependencies**: `ArticleListComponent`, `TagsService`, `UserService`, `RouterLink`, `RxLet` (from @rx-angular)

### ArticleComponent

- **File**: `src/app/features/article/pages/article/article.component.ts`
- **What it does**: The single article reader page (`/article/:slug`). Fetches the article, its comments, and the current user in parallel. Renders article body as Markdown. Shows edit/delete buttons to the article author, and a comment form to logged-in users.
- **Key dependencies**: `ArticlesService`, `CommentsService`, `UserService`, `MarkdownPipe`, `ArticleMetaComponent`, `ArticleCommentComponent`, `FavoriteButtonComponent`, `FollowButtonComponent`

### EditorComponent

- **File**: `src/app/features/article/pages/editor/editor.component.ts`
- **What it does**: The article creation and editing form (`/editor` and `/editor/:slug`). In edit mode, loads the existing article and checks the current user is the author. Manages the tag list as a signal. Saves via `ArticlesService`.
- **Key dependencies**: `ArticlesService`, `UserService`, `Router`, `ReactiveFormsModule`, `ListErrorsComponent`

### ArticleListComponent

- **File**: `src/app/features/article/components/article-list.component.ts`
- **What it does**: A reusable paginated list of articles. Accepts a configuration object (filters, feed type, page number) as input and fetches matching articles from the API. Shows a loading state while fetching and emits a `pageChange` event for pagination.
- **Key dependencies**: `ArticlesService`, `ArticlePreviewComponent`

### ArticlePreviewComponent

- **File**: `src/app/features/article/components/article-preview.component.ts`
- **What it does**: A single article card showing the title, description, author, date, and favorite count. Handles an optimistic favorite toggle locally using signals (updates the count immediately without waiting for the API response).
- **Key dependencies**: `ArticlesService`, `UserService`, `ArticleMetaComponent`, `RouterLink`

### ArticleMetaComponent

- **File**: `src/app/features/article/components/article-meta.component.ts`
- **What it does**: The author block shown on article cards and at the top of the article reader. Displays the author's avatar, name (as a link to their profile), and the article date. Uses `ng-content` so callers can slot in action buttons.
- **Key dependencies**: `RouterLink`, `DatePipe`, `DefaultImagePipe`

### ArticleCommentComponent

- **File**: `src/app/features/article/components/article-comment.component.ts`
- **What it does**: Renders a single comment. Shows the author's avatar, name, and comment text. Displays a delete icon only if the logged-in user is the comment author.
- **Key dependencies**: `UserService`, `DefaultImagePipe`, `DatePipe`, `RouterLink`

### FavoriteButtonComponent

- **File**: `src/app/features/article/components/favorite-button.component.ts`
- **What it does**: A heart/favorite button that can be placed anywhere. If the user is not logged in, clicking it redirects to `/register`. Otherwise it toggles the favorite state and emits the updated article.
- **Key dependencies**: `ArticlesService`, `UserService`, `Router`

---

## Features — Profile

### ProfileComponent

- **File**: `src/app/features/profile/pages/profile/profile.component.ts`
- **What it does**: The shell for a user's public profile page (`/profile/:username`). Loads the profile data and determines whether the viewer is looking at their own profile (to show "Edit Settings" instead of a follow button). Contains a `<router-outlet>` for the Articles / Favorites tabs.
- **Key dependencies**: `ProfileService`, `UserService`, `FollowButtonComponent`, `RouterLink`

### ProfileArticlesComponent

- **File**: `src/app/features/profile/components/profile-articles.component.ts`
- **What it does**: The "My Articles" tab on a profile page. Renders `ArticleListComponent` filtered to only show articles by that profile's username. Reads the username from the parent route.
- **Key dependencies**: `ArticleListComponent`

### ProfileFavoritesComponent

- **File**: `src/app/features/profile/components/profile-favorites.component.ts`
- **What it does**: The "Favorited Articles" tab on a profile page. Renders `ArticleListComponent` filtered to only show articles favorited by that user.
- **Key dependencies**: `ArticleListComponent`

### FollowButtonComponent

- **File**: `src/app/features/profile/components/follow-button.component.ts`
- **What it does**: A follow/unfollow button for a user profile. Redirects unauthenticated users to `/login`. On toggle, calls `ProfileService` and emits the updated profile object to the parent.
- **Key dependencies**: `ProfileService`, `UserService`, `Router`

---

## Features — Settings

### SettingsComponent

- **File**: `src/app/features/settings/settings.component.ts`
- **What it does**: The account settings form (`/settings`) where users can update their avatar URL, username, bio, email, and password. Pre-fills from the current user. Also contains the logout button.
- **Key dependencies**: `UserService`, `ReactiveFormsModule`, `Router`, `ListErrorsComponent`

---

## Shared

### ListErrorsComponent

- **File**: `src/app/shared/components/list-errors.component.ts`
- **What it does**: Accepts an `Errors` object (from API validation responses) and renders them as a styled list. Used on the login, register, editor, and settings forms.
- **Key dependencies**: None (pure display component)

---

## Directives

### IfAuthenticatedDirective

- **File**: `src/app/core/auth/if-authenticated.directive.ts`
- **What it does**: A structural directive (`*ifAuthenticated="true/false"`) that shows or hides DOM elements based on login state. Used in templates to conditionally render auth-gated content.
- **Key dependencies**: `UserService`

---

## Pipes

### DefaultImagePipe

- **File**: `src/app/shared/pipes/default-image.pipe.ts`
- **What it does**: Returns a default avatar SVG path if the input image URL is null, undefined, or empty. Used on all avatar `<img>` tags.
- **Key dependencies**: None

### MarkdownPipe

- **File**: `src/app/shared/pipes/markdown.pipe.ts`
- **What it does**: An async pipe that converts a Markdown string to safe HTML using the `marked` library. Sanitizes the output to prevent XSS before rendering.
- **Key dependencies**: `marked`, Angular `DomSanitizer`

---

## HTTP Interceptors (not components, but part of the request pipeline)

### apiInterceptor

- **File**: `src/app/core/interceptors/api.interceptor.ts`
- **What it does**: Prepends `https://api.realworld.show/api` to every HTTP request URL.

### tokenInterceptor

- **File**: `src/app/core/interceptors/token.interceptor.ts`
- **What it does**: Reads the JWT from localStorage and adds it as an `Authorization: Token <jwt>` header to every request when the user is logged in.

### errorInterceptor

- **File**: `src/app/core/interceptors/error.interceptor.ts`
- **What it does**: Catches HTTP errors globally. Logs the user out on a 401 response (expired session). Normalizes all API error responses into a consistent shape for components to display.
