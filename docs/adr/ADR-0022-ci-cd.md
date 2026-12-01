# ADR-0022. CI/CD: GitHub Actions, гейт по проверкам и Cloudflare Pages

**Статус:** ✅ Принято
**Дата:** 2026-11-16, ред. 2026-12-01
**Область:** CI/CD, деплой
**Связанные:** ADR-0002, ADR-0003, ADR-0021, ADR-0023, ADR-0024
**Ревью:** статус ✅ ставится только после ревью владельца продукта; агент не переводит документы в ✅ самостоятельно.

## Контекст

CI сейчас — один job `verify` (`.github/workflows/ci.yml`): `npm ci` → typecheck →
test → coverage → format → build → lint → бюджет строк и grep-запреты → HTTP smoke
`dist`. Триггеры — `push: [main, dev, feature/**]` и все PR.

Проблемы, которые нужно закрыть:

- браузерный smoke (`11/11`, `npm run smoke:browser`) в CI **не запускается** — README
  фиксирует, что Chromium в CI не ставится; единственная проверка реального DOM
  остаётся локальной;
- деплоя нет: `dist` — артефакт сборки, собранный код никуда не попадает;
- `main` содержит только коммит `init`, поэтому любой деплой «как есть» опубликовал бы
  версию до 1.8;
- push в `feature/**` и PR на ту же ветку дают два прогона: `concurrency` по `github.ref`
  их не схлопывает;
- версий в git нет (тегов ноль), релиз существует только как текст в README.

## Решение

1. **Платформа CI:** GitHub Actions (менять не нужно).
2. **Деплой:** Cloudflare Pages, **direct upload** через `wrangler pages deploy dist`,
   а не Git integration. Причина — единственный путь сборки и гейт по проверкам:
   job деплоя зависит от зелёных `build`/`browser`; лимит 500 сборок/мес не расходуется.
3. **Проект Pages:** `mathlearn`; прод — ветка `main`; preview для каждого PR
   (`--branch=pr-<N>`), URL публикуется комментарием в PR. Домены: `mathlearn.ru` —
   российский сегмент (основной, подключается первым), `mathlearn.app` — мировой
   (в планах); оба — custom domains Cloudflare Pages в своих DNS-зонах.
   Фактический адрес проекта — `mathlearn-d68.pages.dev`: имя `mathlearn.pages.dev`
   занято в общем пространстве Pages, суффикс добавил Cloudflare. Preview-алиасы имеют
   вид `pr-<N>.mathlearn-d68.pages.dev`; workflow не зависит от суффикса.
4. **Декомпозиция jobs:**
   - `static` — Prettier, ESLint, `tsc --noEmit`, бюджет строк и grep-запреты;
   - `test` — `vitest run --coverage`, артефакт покрытия;
   - `build` — `tsc --noEmit && vite build`, HTTP smoke `dist`, артефакт `dist`;
   - `browser` — `smoke:browser` на пинированном Chromium;
   - `deploy-preview` — PR, `needs: [static, test, build, browser]`;
   - `deploy-prod` — `push` в `main`, те же `needs`.
5. **Триггеры:** `pull_request` (в `main`) и `push: [main]`. `feature/**` и `dev`
   убираются — см. ADR-0024.
6. **Права:** `permissions: contents: read`; секреты `CLOUDFLARE_API_TOKEN`
   (Pages:Edit) и `CLOUDFLARE_ACCOUNT_ID` — только в GitHub, не в репозитории;
   деплой не запускается для PR из форков.
7. **Версия Node:** 22 LTS в CI (совпадает с текущим), `.nvmrc`; локальная 26
   допустима, но критерий — прогон на 22.
8. **Релизы:** annotated tag `vX.Y.Z` на `main` после release-PR; GitHub Release
   через `gh release create --generate-notes`; CI проверяет `tag == package.json`.
   Версия в README обновляется в том же release-PR.
9. **Таймауты:** 15 минут на `static`/`test`, 20 на `build`/`browser`, 10 на деплой.
10. **Preview закрыт Cloudflare Access (Zero Trust):** ⏸️ **отложено**
    (ред. 2026-12-01). Zero Trust требует включения продукта и платёжного метода,
    которого нет. Пока preview публичный: черновик открывается по ссылке
    `pr-<N>.mathlearn-d68.pages.dev`. Риск принят: на preview нет пользовательских
    данных, секретов и бэкенда — это та же статическая сборка, только свежая.
    Вернуться к Access, когда появится способ включить Zero Trust; альтернатива —
    выключить preview-деплой переменной репозитория.
11. **Sourcemap:** собирается только в CI и уходит артефактом для отладки.
    В прод-бандл не попадает: `build.sourcemap` включается переменной окружения
    только в CI (`SOURCEMAP=true`), локальная и прод-сборка — без sourcemap.

Эскиз (не финальный YAML):

```yaml
name: ci
on:
    pull_request:
    push:
        branches: [main]
permissions:
    contents: read
jobs:
    static: ...
    test: ...
    build: ...
    browser: ...
    deploy-preview:
        if: github.event_name == 'pull_request'
        needs: [static, test, build, browser]
    deploy-prod:
        if: github.ref == 'refs/heads/main'
        needs: [static, test, build, browser]
```

## Альтернативы

| Вариант | Плюсы | Минусы | Почему нет |
|---|---|---|---|
| Cloudflare Pages Git integration | минимум настройки, preview «из коробки» | деплой не ждёт CI; 500 сборок/мес; секреты Cloudflare получают доступ к репо | гейт по проверкам важнее простоты |
| GitHub Pages | бесплатно, ноль секретов | нет preview на PR | нет окружений для ревью |
| Netlify/Vercel | preview, хороший DX | ещё один аккаунт и слой | Cloudflare уже выбран |
| Свой VPS + nginx | полный контроль | обновления, TLS, бэкапы — вручную | не для статического SPA |
| Оставить браузерный smoke локально | ноль затрат CI | UX-регресс проходит CI | критерий приёмки перестаёт работать |

## Последствия

- ✅ Деплой только после зелёных проверок; прод и preview — один и тот же артефакт.
- ✅ Быстрый фидбек: `static` падает за ~1 минуту, не дожидаясь тестов.
- ✅ Preview-URL на каждый PR — можно смотреть до мержа.
- ✅ Sourcemap не утекает в прод, но остаётся в артефактах CI для разбора падений.
- ⚠️ +1–2 минуты CI на браузерный job и риск флаков (нужен пин версии браузера).
- ⚠️ Секреты Cloudflare в GitHub Actions — нужен токен с минимальными правами
  (Pages:Edit на конкретный аккаунт) и ротация.
- ⚠️ Preview публичный: адреса предсказуемы (`pr-<N>.<project>.pages.dev`), черновик
  может открыть любой, у кого есть ссылка. Принято сознательно до включения Access —
  на preview нет данных, секретов и бэкенда.
- ⚠️ Тег и `package.json` надо синхронизировать вручную — или падать в CI.

## Критерий проверки

- PR с изменением в `src/**` получает preview-URL и не деплоится в прод.
- Мерж в `main` с красным `browser` не приводит к деплою.
- `git tag --points-at HEAD` на релизном коммите равен `v` + `package.json.version`.
- В `dist/` релизной сборки нет `.map`-файлов.

## Открытые вопросы

- Когда подключать `mathlearn.app` и нужен ли под мировую версию отдельный проект Pages.
- Срок жизни preview-деплоев (очистка старых).
- Когда включать Zero Trust и закрывать preview; нужен ли платёжный метод или
  доступен бесплатный тариф без карты.
- Выключать ли preview-деплой переменной репозитория, пока Access не включён.

## Изменения

- 2026-11-16 — принято.
- 2026-12-01 — §10 (Access на preview) отложен: Zero Trust требует включения и
  платёжного метода. Preview остаётся публичным сознательно. Зафиксирован фактический
  адрес проекта `mathlearn-d68.pages.dev`.
