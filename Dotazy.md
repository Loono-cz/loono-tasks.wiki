## Samovysetření

### Uživatelé, kteří se alespoň 1x vyšetřili

 TODO overit spravne stavy WAITING_FOR_RESULT vs WAITING_FOR_CHECKUP

`select r.account_id 
from selfexamination_record r join account a on r.account_id = a.id
where r.status = 'COMPLETED' or r.status = 'WAITING_FOR_RESULT'
group by r.account_id
;`

### Uživatelé, kteří si něco našli
(nutno ověřit, zatím obsahuje jen result FINDING, NOT_OK. Nevím, jestli nechybí case, kdy bylo podezření, ale výsledek dopadl OK)

`select a.id, a.sex from selfexamination_record_aud r join account a on r.account_id = a.id`
`where  r.RESULT = 'FINDING' group by a.id`

### Uživatelé, kteří si našli nález

`select a.id, a.sex from selfexamination_record_aud r join account a on r.account_id = a.id
where  r.RESULT = 'NOT_OK' group by a.id`

### TODO
pravidelně se vyšetřující uživatelé ...

##  Prohlídky

### Seznam uživatelů, kteří si vytvořili alespoň 1 prohlídku (i zrušené)

`SELECT ex.account_id
FROM public.examination_record_aud ex where first_exam='false' group by ex.account_id;`