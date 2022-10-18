### Angular-Slickgrid and [Slickgrid-Universal](https://github.com/ghiscoding/slickgrid-universal)

Whenever you want to update your Angular-Slickgrid, you should also **always** update any Slickgrid-Universal package you might have at the same time as your Angular-Slickgrid and you should be fine. If you have problem, below is a list of compatible versions.

| Angular-Slickgrid | Slickgrid-Universal |
|-----------------|---------------------|
|  5.0.x          |        [2.0.x](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v2.0.0) |
|  4.3.x          |        [1.4.0](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.4.0) |
|  4.2.x          |        [1.3.7](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.3.7) |
|  4.1.x          |        [1.2.6](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.2.6) |
|  4.0.x          |        [1.1.x](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.1.1) |

### ngx-translate Compatibility

If you are facing any issues with `ngx-translate` library while building your Angular Project. You need to make sure that `@ngx-translate/core` is part of your dependencies, that is also true even when using a single Locale, that is because it is a `peerDependency` of Angular-Slickgrid. The reason is because, we use `@Optional() TranslateService` in the lib and for that to work, we still need it to be installed, but don't worry it should still be removed by the tree shaking process after a running a production build. See their version compatibility table below

| Angular Version | @ngx-translate/core |
|-----------------|---------------------|
|  13+ (Ivy only) |        14.x+        |
|  10-13          |        13.x+        |
|  8-9            |        12.x+        |
|  7              |        11.x+        |