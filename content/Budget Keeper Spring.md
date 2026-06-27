---
title: Budget Keeper Spring
draft: false
date: 2024-06-10
github: https://github.com/jezinka/budget-keeper-spring
cel:
  - log wydatków
start: 2021-09-16
języki:
  - "[[java]]"
  - "[[javascript]]"
---
Zastąpił arkusz Google'a i wyświetla ile i na co wydaję. 
![[Pasted image 20260615124818.png]]

Potrafi agregować dane i wyświetlać na wykresach. 
![[Pasted image 20260615122838.png]]
![[Pasted image 20260615130403.png]]
Ostatnim dodatkiem jest integracja z MyFund i wykres wartości portfela "Wszystko". Dodatkowo odznaczane są kolejne etapy do FIRE. 
![[Pasted image 20260615124609.png]]

Działa na dockerze. Jest podłączony pod kolejkę RabbitMQ zasilaną z serwisu [[Budget Keeper]]. 