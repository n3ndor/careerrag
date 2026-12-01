---
id: work-qompyl
title: Qompyl - Full Stack Engineer (October 2026 - present, part time)
type: profile
updated: 2026-12-01
---

Since October 2026 Nandor works part time as a Full Stack Engineer for Qompyl, a
US company (remote), with fixed weekly meetings. Qompyl builds a no-code trading
strategy builder for iOS, Android and web: users put together a strategy on a
canvas from indicator blocks (RSI, MACD, ADX, Stochastic and others), set entry,
stop loss and take profit, backtest it and paper trade it. The product is a
microservice monorepo that many engineers have contributed to; a soft launch was
planned for December 2026.

What he built in his first month (14 merged pull requests):

- Strategy builder app (React Native and Expo): the asset selection screens,
  consistent indicator settings (advanced settings, and a "Most Popular" list that
  still shows when the ranking service is slow or fails), risk per trade
  validation, and keyboard handling on iOS and Android.
- A three-screen onboarding flow shown once per install, in English, Spanish and
  Japanese.
- Canvas zoom from 3% to 200% with a Fit action, tested on strategies with 30 and
  60 blocks, including a fix for scroll drift on the web build.
- Strategy status badges that show the live engine state instead of the saved
  state, with one shared rule for every screen that shows it.
- The backtest review ("what this backtest tests") restored, with request
  numbering so a slow older answer can never overwrite a newer one.
- A backend performance fix in Python and SQLAlchemy: opening a strategy issued
  more SQL statements the more conditions it had (an N+1 pattern). After the fix
  it takes a flat 26 statements instead of up to 59, and an integration test pins
  that number so it cannot creep back.

How he works there: every pull request is written test first, with negative
checks that put the old behaviour back to prove the tests actually fail. When an
acceptance criterion could not be met as written, he said so to the product owner
with the reason instead of shipping something that only looked done.

Stack: Expo, React Native, React 19, TypeScript, Zustand, TanStack Query,
Reanimated, Supabase, Jest; Python, FastAPI, SQLAlchemy, Pydantic, PostgreSQL,
Celery, Redis; Docker Compose, Azure DevOps, Jira.
