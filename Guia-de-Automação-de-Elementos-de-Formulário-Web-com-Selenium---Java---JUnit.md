# Guia de Automação de Elementos de Formulário Web com Selenium + Java + JUnit

Fortaleza, segunda-feira, 28 de abril de 2025

***

# Automacao de Formularios Web com Selenium + JUnit (Java)

## Estrutura Padrao

```java
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class FormularioTest {

    WebDriver driver;

    @Before
    public void setUp() {
        driver = new ChromeDriver();
        driver.get("https://url-do-seu-formulario.com");
    }

    @After
    public void tearDown() {
        driver.quit();
    }

    @Test
    public void preencherFormulario() {
        // Exemplos de interacoes estao listados abaixo
    }
}
```

---

# Elementos e Interacoes

## 1. Campo de Texto (`<input type="text">`)

**Localizacao:**

```java
WebElement campoTexto = driver.findElement(By.id("campoTextoId"));
```

**Interacao:**

```java
campoTexto.sendKeys("Texto a ser digitado");
campoTexto.clear();
```

---

## 2. Area de Texto (`<textarea>`)

**Localizacao:**

```java
WebElement areaTexto = driver.findElement(By.id("areaTextoId"));
```

**Interacao:**

```java
areaTexto.sendKeys("Texto para a area de texto");
areaTexto.clear();
```

---

## 3. Botao (`<button>`, `<input type="submit">`, `<input type="button">`)

**Localizacao:**

```java
WebElement botao = driver.findElement(By.id("botaoId"));
```

**Interacao:**

```java
botao.click();
```

---

## 4. Link (`<a>`)

**Localizacao:**

```java
WebElement link = driver.findElement(By.linkText("Texto do Link"));
```

**Interacao:**

```java
link.click();
```

---

## 5. Caixa de Selecao Unica (`<select>` simples)

**Localizacao:**

```java
WebElement dropdown = driver.findElement(By.id("selectId"));
Select select = new Select(dropdown);
```

**Interacao:**

```java
select.selectByVisibleText("Opcao Desejada");
select.selectByValue("valor");
select.selectByIndex(2);
```

---

## 6. Caixa de Selecao Multipla (`<select multiple>`)

**Localizacao:**

```java
WebElement multiSelect = driver.findElement(By.id("multiSelectId"));
Select selectMultiple = new Select(multiSelect);
```

**Interacao:**

```java
selectMultiple.selectByVisibleText("Opcao 1");
selectMultiple.selectByVisibleText("Opcao 2");
selectMultiple.deselectByVisibleText("Opcao 1"); // desmarca
selectMultiple.deselectAll(); // desmarca tudo
```

---

## 7. Caixa de Selecao (Checkbox)

**Localizacao:**

```java
WebElement checkbox = driver.findElement(By.id("checkboxId"));
```

**Interacao:**

```java
if (!checkbox.isSelected()) {
    checkbox.click(); // marca
}

if (checkbox.isSelected()) {
    checkbox.click(); // desmarca
}
```

---

## 8. Botao de Opcao (Radio Button)

**Localizacao:**

```java
WebElement radioButton = driver.findElement(By.id("radioButtonId"));
```

**Interacao:**

```java
if (!radioButton.isSelected()) {
    radioButton.click(); // marca
}
```

---

## 9. Upload de Arquivo (`<input type="file">`)

**Localizacao:**

```java
WebElement uploadArquivo = driver.findElement(By.id("uploadId"));
```

**Interacao:**

```java
uploadArquivo.sendKeys("/caminho/para/seu/arquivo.txt");
```

---

## 10. Imagem (`<img>`)

**Localizacao:**

```java
WebElement imagem = driver.findElement(By.id("imagemId"));
```

**Interacao:**

```java
imagem.click();
```

---

# Exemplo Pratico com Todos os Elementos

```java
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class FormularioTest {

    WebDriver driver;

    @Before
    public void setUp() {
        driver = new ChromeDriver();
        driver.get("https://url-do-seu-formulario.com");
    }

    @After
    public void tearDown() {
        driver.quit();
    }

    @Test
    public void preencherFormulario() {
        WebElement campoTexto = driver.findElement(By.id("campoTextoId"));
        campoTexto.sendKeys("Preenchendo texto");
        campoTexto.clear();

        WebElement areaTexto = driver.findElement(By.id("areaTextoId"));
        areaTexto.sendKeys("Preenchendo textarea");

        WebElement checkbox = driver.findElement(By.id("checkboxId"));
        if (!checkbox.isSelected()) {
            checkbox.click();
        }

        WebElement radioButton = driver.findElement(By.id("radioButtonId"));
        if (!radioButton.isSelected()) {
            radioButton.click();
        }

        WebElement dropdown = driver.findElement(By.id("selectId"));
        Select select = new Select(dropdown);
        select.selectByVisibleText("Opcao 1");

        WebElement multiSelect = driver.findElement(By.id("multiSelectId"));
        Select selectMultiple = new Select(multiSelect);
        selectMultiple.selectByVisibleText("Opcao A");
        selectMultiple.selectByVisibleText("Opcao B");

        WebElement uploadArquivo = driver.findElement(By.id("uploadId"));
        uploadArquivo.sendKeys("/caminho/do/arquivo.txt");

        WebElement botao = driver.findElement(By.id("botaoId"));
        botao.click();
    }
}
```

