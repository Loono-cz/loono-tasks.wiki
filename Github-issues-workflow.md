# Github issues workflow

Popisuje jak pracovat s projektovými boardy.

## Obsah

- [Github issues workflow](#github-issues-workflow)
  - [Obsah](#obsah)
  - [Swimlanes](#swimlanes)
    - [Not Started](#not-started)
    - [In progress](#in-progress)
    - [Review](#review)
    - [Done](#done)
  - [Přechody](#přechody)
    - [In progress -> Review](#in-progress---review)
    - [In progress -> Done](#in-progress---done)
    - [Review -> In progress](#review---in-progress)
    - [Review -> Done](#review---done)
    - [Done -> In progress](#done---in-progress)

## Swimlanes

Obsahují jednotlivé entity. Entita obecně představuje epic, story, task (cokoliv, co jde vizualizovat jako jednotku práce). Pro zjednodušení je v následujícím textu použit souhrnný výraz **úkol**.

Charakterizují status úkolu.

### Not Started

V tomto sloupci jsou úkoly, na kterých ještě nebyla zahájena práce. K úkolu může být přiřazen řešitel. Jedná se o jediný sloupec, kde úkol může být ve stavu draft. Úkol z tohoto sloupce řešitel typicky přesouvá do sloupce **In progress**.

### In progress

Rozpracované úkoly. Úkoly s tímto statusem mají přiřazené(ho) řešitele.

### Review

Úkol připraven ke kontrole jinou osobou než řešitelem. 

### Done

Uzavřený úkol (z pohledu vývoje), nebo úkol připraven k otestování. Není-li k úkolu přiřazena osoba, je úkol považován za ukončený (viz. [Review -> Done](#review---done))

## Přechody

Procesní záležitosti spojené se změnou statusu/swimlane.

### In progress -> Review

Ukončena práce (typicky vývojářská) na úkolu. Řešitel přiřazuje k úkolu osobu, která provádí kontrolu, nebo ponechá pole `Assignees` prázdné, což značí, že je možné přiřadit si úkol ke kontrole.

### In progress -> Done

V některých případech je možné vynechat status **Review** (např. oprava DQ v DB). Platí stejná pravidla jako pro přechod [Review -> Done](#review---done)

### Review -> In progress

Po proběhlé kontrole (typicky code review) byla zjištěna nutnost dalších úprav. Kontrolol přiřazuje k úkolu zpátky řešitele.

### Review -> Done

Kontrola úkolu proběhla v pořádku. Úkol se uzavírá, nebo je připraven k testování. K úkolu kontrolor přiřazuje testera (v pořadí zástupce UX, BA, PO), nebo ponechá pole `Assignees` prázdné, což značí, že životní cyklus úkolu je ukončen.

### Done -> In progress

V průběhu testování byla zjištěna nutnost dalších úprav nebo oprav. Tester (UX, BA, PO) přiřazuje k úkolu původního řešitele.
