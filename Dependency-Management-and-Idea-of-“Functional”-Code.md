> TL;DR: For working with dependencies in this project, I decided to sacrifice the functional “purity” in favor of brevity. However, I borrowed some ideas from FP like “partial application as an analog for DI“ to make the code easier to test.

Functional programming rejects the idea of dependencies. Pure functions can't call impure functions because that would make them impure. Instead, the [pure functions must be composed in an impure context](https://blog.ploeh.dk/2017/02/02/dependency-rejection/). This by default leads to the Ports-Adapters architecture.

In this project, I decided to not follow the path of completely separating the “decision” and “effects” to make the code a bit shorter. It's not “pure FP”, but the goal wasn't to get “functional” but to allow comfortable testing and replacing services if needed.

---

The “canonical” way to do this would be to separate IO (“effects”) and the “decision”. For example, in the `listing` query it would look like this:

```ts
// decision:
const allNames = (files: List<FileName>) => 
  allNames 
    .filter(isMdx)
    .map((fileName) => fileName.replace(".mdx", ""))

// IO + composition:
const allNamesComposition = (query) => () => {
  // Impure:
  const files = fs.readdirSync(directoryFor(query))

  // Pure:
  const names = allNames(files)
  return names

  // Impure; if there were effects, they would be here.
}
```

In that case, we could avoid “injecting” dependencies and cover only the “decision” part with tests. We wouldn't need to mock anything. But that seems like overengineering to me because there isn't much “logic” here in this project and this module in particular.

---

In a slightly more brushed up way it could look like this. For listings:

```ts
import type { PostId } from "@core/post";
import type { FileName, QueryKind } from "@persistence/types";
import { directoryFor } from "@persistence/utils";

import { readdirSync } from "fs";

export const fromFiles = (files: List<FileName>): List<PostId> =>
  files.filter((file) => file.endsWith(`.mdx`)).map((file) => file.replace(".mdx", ""));

const listingComposition = (query: QueryKind) => () => {
  // Impure:
  const files = readdirSync(directoryFor(query));

  // Pure:
  const listing = fromFiles(files);
  return listing;
};

export const projectList = listingComposition("projects");
export const noteList = listingComposition("notes");
export const talkList = listingComposition("talks");
```

For post:

```ts
import type { PostId } from "@core/post";
import type { ContentDirectory, QueryKind } from "@persistence/types";
import { directoryFor } from "@persistence/utils";
import { readFileSync } from "fs";
import path from "path";

export const buildPostPath = (directory: ContentDirectory, postId: PostId) => path.join(directory, postId);

const postComposition = (query: QueryKind) => (postId: PostId) => {
  // Impure:
  const directory = directoryFor(query);

  // Pure:
  const postPath = buildPostPath(directory, postId);

  // Impure:
  return readFileSync(postPath, "utf-8");
};

export const getProject = postComposition("projects");
export const getNote = postComposition("notes");
export const getTalk = postComposition("talks");
```

For posts:

```ts
import type { ContentDirectory, FileName, QueryKind } from "@persistence/types";
import { directoryFor, isMdx } from "@persistence/utils";
import { readdirSync, readFileSync } from "fs";
import path from "path";

type FilePath = string;

export const allFiles = (directory: ContentDirectory, files: List<FileName>): List<FilePath> =>
  files.filter(isMdx).map((fileName) => path.join(directory, fileName));

const postsComposition = (query: QueryKind) => () => {
  // Impure:
  const directory = directoryFor(query);
  const filenames = readdirSync(directory);

  // Pure:
  const filePaths = allFiles(directory, filenames);

  // Impure:
  return filePaths.map((filePath) => readFileSync(path.join(directory, filePath), "utf-8"));
};

export const allProjects = postsComposition("projects");
export const allNotes = postsComposition("notes");
export const allTalks = postsComposition("talks");
```

So basically, in this case, I'd need to test only these 3 functions:
- `fromFiles`
- `buildPostPath`
- `allFiles`

Everything else is considered impure and composed in an impure context. This is a true dependency rejection in its natural sense.

For me, it seems more verbose and like an overhead, however, it indeed is much simpler to test. Although, kinda tiresome to split the logic and “IO” every time for every module, but that's what's required for the code to be “functional” I guess.

---

If we use adapters, it becomes even more decoupled but more complicated as well. Here's the implementation of `post` query with using adapters:

```ts
import type { ContentDirectory, FileName, QueryKind } from "@persistence/types";
import { isMdx } from "@persistence/utils";
import { contentOf, directoryFor, filesIn, join } from "./adapters";

type FilePath = string;

const allFiles = (directory: ContentDirectory, files: List<FileName>): List<FilePath> =>
  files.filter(isMdx).map((fileName) => join(directory, fileName));

const postsComposition = (query: QueryKind) => () => {
  // Impure:
  const directory = directoryFor(query);
  const filenames = filesIn(directory);

  // Pure:
  const filePaths = allFiles(directory, filenames);

  // Impure:
  return filePaths.map((filePath) => contentOf(directory, filePath));
};

export const allProjects = postsComposition("projects");
export const allNotes = postsComposition("notes");
export const allTalks = postsComposition("talks");
```

Adapters rough draft implementation:

```ts
import { currentLocale as locale } from "@env/locale";
import { BASE_DIRECTORY } from "@persistence/const";
import system from "fs";
import path from "path";

const createDirectoryFor =
  ({ path, locale }) =>
  (query) =>
    path.join(BASE_DIRECTORY, locale, query);

const createFilesIn =
  ({ system }) =>
  (directory) =>
    system.readdirSync(directory);

const createContentOf =
  ({ system, path }) =>
  (directory, file) =>
    system.readFileSync(path.join(directory, file), "utf-8");

const createJoin =
  ({ path }) =>
  (directory, file) =>
    path.join(directory, file);

export const join = createJoin({ path });
export const directoryFor = createDirectoryFor({ path, locale });
export const filesIn = createFilesIn({ system });
export const contentOf = createContentOf({ system, path });
```

Even though it's more “functional”, I don't feel like I need all of it in the project. Yeah, it's making it easier to test the “logic” of the module but I still need to test that adapters trigger correct side effects. Although, it follows the SoC more strictly since there's only one place where the module is connecting to the outside world—adapters.

---

I decided that it was a good exercise to try and write the module in a “more functional” way but I also thought that I didn't need to make the whole project like that. Even though it's cleaner and more “correct”, I still think that in this project it's not necessary.