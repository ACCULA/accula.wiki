# Frontend Development Stack

## What

* Фронтенд фреймворк, который будет ходить к нашему серверу за данными по REST/gRPC/GraphQL, отображать их пользователю и позволять редактировать настройки
* Данные:
  * Админка для настройки параметров работы поиска дубликатов
  * Список PR к отслеживаемым проектам
  * Отображнеие графа заимствований кода для каждого PR
  * Отображение diff между несколькими PR по клику на дугу в графе заимствований
  * ...
* Поддержка авторизации
* Простая ролевая модель
  * Для админа - read-write права
  * Для остальных - read-only права

## Language

### [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* Interpreted (JIT-compiled) programming language
* ECMAScript standard
* The only scripting language for Web pages

### [TypeScript](https://www.typescriptlang.org/)
* __Typed__ superset of JavaScript that compiles to plain JavaScript

### Summary
The obvious choice in favor of a typed language - __TypeScript__.

## Frameworks

### [jQuery](https://github.com/jquery/jquery)
* Библиотека для манипуляции элементами DOM-дерева и организации запросов
* Не полноценный UI-фреймворк в отличии от React-Angular-Vue
* Придется использовать server-side rendering
* Много низкоуровеных манипуляций на уровне DOM-дерева
* Есть [мнение](https://medium.com/javascript-in-plain-english/jquery-will-die-soon-heres-why-976a6b8105e1), что технология умирает
* Не модно в 2к20

### [Angular](https://github.com/angular/angular)
* Поддерживается компанией Google
* Самый старый из тройки React-Angular-Vue
* Довольно тяжеловесная библиотека
* Сложнее, чем React и Vue
* Есть Dependency Injection
* Не использует Virtual DOM (потенциально худший perfomance)

### [React](https://github.com/facebook/react)
* Поддерживается компанией Facebook
* Самый популярный по Google Trends (больше готовых решений и примеров)
* Позволяет комбинировать разметку и JS-код
* Отличный тулинг: [react-developer-tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi), [create-react-app](https://github.com/facebook/create-react-app), ...
* Один человек в команде имел опыт работы с React

### [Vue](https://github.com/vuejs/vue)
* Не поддерживается крупными корпорациями
* Самый молодой из тройки React-Angular-Vue
* В каком-то смысле собрал лучшее из Angular и React
* Недостаточно популярен в сравнении с конкурентами

### Summary

![Google Trends](https://i.gyazo.com/29a7ba1e1cb05720f8a59e74f7d4d30b.png)

На самом деле, можно выбрать любой фреймворк и реализовать UI на нем. Но, ввиду большей популярности, хорошему тулингу и предыдущему опыту работы, предлагается сделать выбор в пользу __React__.

## Package manager

### [npm](https://www.npmjs.com/)
* More popular
* Battle-tested
* Had experience with npm

### [Yarn](https://yarnpkg.com/)
* Newer than npm
* Fixes a lot of npm's issues
* Easier to use
* Caches dependencies
* Faster than npm due to parallel operations

### Summary
Let's use a nice and fancy package manager - __Yarn__.

## Build system

### [webpack](https://webpack.js.org/)
* De-facto standard in the frontend world

### [react-scripts](https://www.npmjs.com/package/react-scripts)
* Preconfigured and hidden webpack + balel for React applications

### Summary
For React-based applications __react-scripts__ is more convenient and easier to use.

## Libraries

### Graph visualization
* https://github.com/danielcaldas/react-d3-graph
* https://github.com/uber/react-vis-force

### Code diff
* https://github.com/otakustay/react-diff-view
* https://github.com/praneshr/react-diff-viewer
