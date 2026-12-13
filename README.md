# Иван · Frontend-разработчик

Разрабатываю интерфейсы на **React и TypeScript**. Работаю со сложными формами и асинхронными запросами. В реестре защищаю черновик при переходе между страницами, в планировщике отслеживаю готовность документов, а в сервисе на Node.js разбираю сбои при синхронизации остатков.

## Личные проекты

| [Реестр граждан](https://github.com/ivanmsk256/citizen-registry) | [WB Stock Sync](https://github.com/ivanmsk256/wb-stock-sync) |
| :--- | :--- |
| [![Демо реестра с аналитикой и поиском](images/registry.png)](https://ivanmsk256.github.io/citizen-registry/) | [![Демо панели сверки остатков](images/stock.png)](https://ivanmsk256.github.io/wb-stock-sync/) |
| Поиск по 1 000 вымышленных записей. Фильтры остаются в URL, а при выходе из редактора можно сохранить черновик. | Сервис сверки остатков FBS для учебного склада Wildberries. В панели видно, какие строки CSV пропущены и почему. |
| [Открыть реестр](https://ivanmsk256.github.io/citizen-registry/) · [Защита черновика](https://github.com/ivanmsk256/citizen-registry/blob/main/src/features/citizens/components/card/sections/shared/useDraftGuard.ts) | [Попробовать панель](https://ivanmsk256.github.io/wb-stock-sync/) · [Логика сверки](https://github.com/ivanmsk256/wb-stock-sync/blob/main/src/sync.ts) |

## Командные проекты

**[Delivery Planner](https://github.com/route-lab-dev/delivery-planner)** · Мобильный планировщик доставок для курьера

Реализовал [подготовку и печать документов](https://github.com/route-lab-dev/delivery-planner/pull/4). Карточки используют один общий запрос, отслеживают готовность каждого документа и повторяют подготовку при сбое. Также работал над [панелями выбора](https://github.com/route-lab-dev/delivery-planner/pull/57) и [полной карточкой встречи](https://github.com/route-lab-dev/delivery-planner/pull/58).

**[Smart Credit Cabinet](https://github.com/12BooBsBot21/smart-credit-cabinet)** · Прототип кредитного конвейера для малого бизнеса

В [первой версии](https://github.com/12BooBsBot21/smart-credit-cabinet/pull/1) связал кабинет предпринимателя, обработку заявки и рабочее место андеррайтера. Подготовил [макеты будущих функций](https://github.com/12BooBsBot21/smart-credit-cabinet/tree/main/docs/mockup) и карту задач для команды.

## Инструменты

| Задача | Технологии |
| --- | --- |
| **Интерфейсы** | TypeScript, JavaScript, React, React Router, CSS Modules, Ant Design, Tailwind CSS |
| **Данные** | Redux Toolkit, RTK Query, TanStack Query, IndexedDB, Zod |
| **Тестирование** | Vitest, React Testing Library, MSW, Node.js Test Runner |
| **Разработка** | Node.js, Vite, Git, GitHub Actions, ESLint, Prettier |
