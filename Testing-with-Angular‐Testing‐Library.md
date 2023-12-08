# Testing Angular-Slickgrid with Angular-Testing-Library

As one of the currently trendy approaches to unit/dom testing your application for behavioral vs internal functionality, Tesing-Library and more specifically the Angular wrapper [Angular Testing Library](https://testing-library.com/docs/angular-testing-library/intro/) have emerged.

These tests are typically based on either Jest or Vitest leveraging jsdom, hence a node environment. Slickgrid supports these cases with the `devMode` options.

```typescript
const { rerender } = await render(GridDemoComponent, {
  imports: [AppModule, AngularSlickgridModule.forRoot({
    ... // any other functionality you want to override
    devMode: {
      containerClientWidth: 1000,  // fake the default container clientWidth since that's not available in jsdom
      ownerNodeIndex: 0 // if no other dynamic stylesheets are created index 0 is fine to workaround an issue with lack of ownerNode
    }
  })],
  ...
});

// rerender so that the initial draw is properly picked up

const rows = document.querySelectorAll('.slick-row')!;
expect(Array.from(rows).length).toBeGreaterThan(0);
await rerender();
```

