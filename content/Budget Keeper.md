---
title: Budget Keeper
date: 2024-06-10
draft: false
github: https://github.com/jezinka/budget-keeper
cel:
  - log wydatków
start: 2021-09-16
języki:
  - python
---
Skrypt zaczytujący maile z banku wysłane na Gmaila i wrzucający je na kolejkę RabbitMQ. Dodatkowo szuka też maili z Allegro i uzupełnia informacje dotyczące przelewu. Stoi na Dockerze i wystawia wspólną sieć dla [[Budget Keeper Spring]]. Co 5 minut odpytuje serwer w poszukiwaniu nowych maili. 

Pierwotnie informacje z maila lądowały w arkuszu Google'owym.