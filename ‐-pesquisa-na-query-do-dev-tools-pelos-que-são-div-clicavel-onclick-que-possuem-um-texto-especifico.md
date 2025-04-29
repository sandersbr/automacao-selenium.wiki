

## ✅ XPath correta:

***

```xpath
//div[@onclick]//span[text()='Convênio Bancário']

```
\
Ou, para garantir que funcione mesmo com espaços extras:
\
xpath | Copiar | Editar
```xpath
//div[@onclick]//span[normalize-space(text())='Convênio Bancário']

```
\
Se quiser encontrar qualquer `<div>` que contenha exatamente esse texto em qualquer parte do conteúdo (não só dentro de `<span>`), pode usar:
\
xpath | Copiar | Editar
```xpath
//div[@onclick][.//span[contains(text(),'Convênio Bancário')]]

```
