## Manual de XPath para Selenium 3.4.0 (Java)

### 1. O que é XPath?
XPath (XML Path Language) é uma linguagem usada para navegar e localizar elementos em documentos XML e HTML. No Selenium, o XPath é utilizado para encontrar elementos na página web, principalmente quando os localizadores tradicionais (ID, name, etc.) não são suficientes.

---

### 2. Tipos de XPath

#### XPath Absoluto
- Começa com `/` e segue a estrutura completa desde a raiz do HTML.
```xpath
/html/body/div[1]/form/input
```

#### XPath Relativo
- Começa com `//` e localiza um elemento a partir de qualquer ponto.
```xpath
//input[@id='email']
```

---

### 3. Sintaxe Comum

| Sintaxe                          | Descrição                                                |
|----------------------------------|------------------------------------------------------------|
| `//tagname`                      | Todos os elementos com a tag `tagname`                    |
| `//tagname[@atributo='valor']`  | Elemento com atributo específico                          |
| `//*[text()='Texto']`           | Elemento com o texto exato                                |
| `//*[contains(text(),'parcial')]`| Texto parcial dentro do elemento                          |
| `//div[@class='menu']//a`       | Link dentro de uma div com classe `menu`                  |
| `//label[contains(@for,'user')]`| Label cujo atributo `for` contém "user"                  |
| `//input[starts-with(@id,'user')]`| Input com ID iniciando por "user"                    |
| `//div[@class='x']//following::input[1]`| Primeiro input após a div com classe "x"        |
| `//td[text()='Nome']/following-sibling::td`| Próxima célula `<td>` após a que contém "Nome" |

---

### 4. Operadores XPath

| Operador | Exemplo                                                  | Descrição                              |
|----------|-----------------------------------------------------------|----------------------------------------|
| `and`    | `//input[@type='text' and @name='email']`               | Ambas condições devem ser verdadeiras |
| `or`     | `//input[@type='text' or @type='password']`             | Uma das condições deve ser verdadeira |
| `not()`  | `//input[not(@type='hidden')]`                          | Negação da condição                    |

---

### 5. Funções XPath

#### contains()
```xpath
//select/option[contains(text(), 'CAIXA')]
```

#### starts-with()
```xpath
//input[starts-with(@id,'user')]
```

#### text()
```xpath
//a[text()='Clique aqui']
```

---

### 6. Localizadores Dinâmicos
Em páginas com IDs e classes dinâmicas, use:
```xpath
//input[contains(@id, 'usuario')]
```

---

### 7. Navegação entre Elementos

| Comando            | Descrição                                |
|--------------------|--------------------------------------------|
| `parent::`         | Sobe um nível                             |
| `child::`          | Desce um nível                            |
| `following::`      | Elementos após o nó atual                 |
| `preceding::`      | Elementos antes do nó atual               |
| `ancestor::`       | Qualquer ancestral do nó atual            |
| `descendant::`     | Todos os descendentes                     |

---

### 8. Exemplo com Selenium 3.4.0 (Java)

```java
WebDriver driver = new ChromeDriver();
driver.get("https://exemplo.com");

WebElement botao = driver.findElement(By.xpath("//button[contains(text(), 'Enviar')"]));
botao.click();
```

---

### 9. Boas Práticas

- Prefira XPath relativo
- Use funções (`contains`, `starts-with`) com atributos dinâmicos
- Evite XPath absoluto, pois são frágeis
- Teste os XPath no DevTools (Ctrl+F na aba Elements)

---

### 10. Próximos passos (opcional)

Deseja incluir nesta versão:
- Exercícios práticos com respostas
- Desafios com sistema RichFaces/JSF
- Cheatsheet PDF com todos os comandos

Posso complementar com base nisso!
