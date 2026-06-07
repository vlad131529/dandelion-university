# Продвинутые React-паттерны

Предмет: [[02 Предметы/08 React/00 Карта предмета|React]]

## Зачем изучать

Паттерны нужны не для коллекции терминов, а чтобы узнавать формы решений в реальном коде: композиция, расширяемые компоненты, управление состоянием, границы ошибок, dependency injection и оптимизация рендеров.

## Паттерны

1. Container / presentational components.
2. Smart / dumb components.
3. Controlled components.
4. Uncontrolled components.
5. Controlled props pattern.
6. State reducer pattern.
7. Props getter pattern.
8. Compound components.
9. Slots через `children`.
10. Children as function.
11. Render props.
12. Higher-Order Components.
13. Proxy component / pass-through wrapper.
14. Wrapper component.
15. Polymorphic component через `as` prop.
16. `asChild` pattern.
17. Headless component.
18. Headless hooks.
19. Renderless component.
20. Adapter component.
21. Facade component.
22. Boundary component.
23. Error Boundary.
24. Suspense Boundary.
25. Portal pattern.
26. Layout component pattern.
27. Provider composition.
28. Context splitting.
29. Selector subscriptions.
30. State machine pattern.
31. Command/event handler pattern.
32. Dependency injection через props.
33. Dependency injection через Context.
34. Custom hook as model.
35. Feature boundary.
36. API layer / service module.
37. Resource hook.
38. Optimistic update pattern.
39. Query hook pattern.
40. Lazy loading и code splitting.
41. Memoization boundary.
42. Ref forwarding.
43. Imperative handle.
44. Smart defaults + explicit overrides.
45. Escape hatch pattern.

## Практика

1. Взять один сложный компонент и описать, какие паттерны в нем уже есть.
2. Сделать compound component для `Tabs`.
3. Сделать polymorphic `Button` через `as`.
4. Сделать proxy component над компонентом из UI-библиотеки.
5. Разделить feature boundary: UI, model, api.

## Литература

1. React Docs - Reusing Logic with Custom Hooks: https://react.dev/learn/reusing-logic-with-custom-hooks
2. React Docs - Passing JSX as Children: https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children
3. React API - forwardRef: https://react.dev/reference/react/forwardRef
4. React API - Suspense: https://react.dev/reference/react/Suspense
5. React API - createPortal: https://react.dev/reference/react-dom/createPortal
