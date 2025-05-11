
***

~~~java
import org.junit.Assert;

Assert.asserEquals(1,1);
~~~
--

~~~java
import static org.junit.Assert.*;

asserEquals(1,1);
~~~
--

***
~~~java
// setar caminho do executável nas propriedades

System.setPrperty("webdriver.chrome.driver","C:/driver/chromedriver.exe");
//ou
System.setPrperty("webdriver.chrome.driver","C:\\driver\\chromedriver.exe");
//ou
System.setPrperty("webdriver.gecko.driver","C:/driver/geckodriver.exe");
//ou
System.setPrperty("webdriver.gecko.driver","C:\\driver\\geckodriver.exe");
//ou
System.setPrperty("webdriver.ie.driver","C:/driver/iedriver.exe");
//ou
System.setPrperty("webdriver.ie.driver","C:\\driver\\iedriver.exe");
~~~
--

***
~~~java
// instanciar o navegador de internet
// abrir o navegador de internet

WebDriver driver = new ChromeDriver();
WebDriver driver = new FirefoxDriver();
WebDriver driver = new IEDriver();
~~~
--

***
~~~java
// navegar para o destino
// navegar para o site da URL informada
// navegar para a página web ou arquivo da página web

driver.get("https://www.google.com");

driver.get("file:///user/index.html");
// da forma acima só irá funcionar se o arquivo estiver neste caminho
// ou seja se o código ou o projeto for criado em outra maquina ou não irá funcionar ou será necessário ter o mesmo caminho no outro computador
// já da forma que está sendo utilizado mais abaixo não importa a máquina.


caminho dinâmico

driver.get("file:///" + System.getProperty("user.dir") + "src/main/resources/index.html");
~~~
--

***
~~~java
Assert.asserEquals(valoresperado, valorrecebidododom);
~~~
--

***
~~~java
// posição e tamanho do browser
driver.manage().window().setSize(new Dimension(1200, 765));
~~~
--

***
~~~java
// maximizar navegador de internet
driver.manage().window().maximize();
~~~
--

***
~~~java
// fechar o browser
driver.close();
driver.quit();

~~~
~~~code
Para listar os processos ativos do chromedriver e chrome:

tasklist | findstr chromedriver
tasklist | findstr chrome


// Para encerrar o processo do chromedriver:

taskkill /F /IM chromedriver.exe


// Para encerrar o processo do chrome (usado nos testes automatizados):

taskkill /F /IM chrome.exe
~~~
--

***
~~~java
// Encontrar um elemento html 

driver.findElement();

// Encontrar um elemento html pelo id

driver.findElement(By.id(null));

// Encontrar um elemento html pelo id e click

driver.findElement(By.id(null)).click;

// Encontrar um elemento html pelo id e escreva 

driver.findElement(By.id(null)).sendKeys(null);
~~~
--

***
~~~java
// verificar se o elemento está selecionado 
// verificar se o elemento está marcado
// verificar se o radio button pou checkbox está marcado

Assert.asserTrue(driver.findElement(null).isSelected());

~~~
--

***
~~~java
// como interagir com combo box

// como verificar a opção que foi selecionada

WebElement elemento = driver.findElement(By.id("elementosForm:escolaridade"));

Select combo = new Select(elemento);
combo.selectByIndex(2);  //inicia com 0, ou seja a primeira posição será sempre 0 (zero)
combo.selectByValue("Superior");
combo.selectByVisibleText("2o grau completo");

Assert.assertEquals("2o grau completo", combo.getFirstSelectedOption().getText());



// verificar as opções do combo box

WebElement elemento = driver.findElement(By.id("elementosForm:escolaridade"));

Select combo = new Select(elemento);

List<WebElement> options = combo.getOptions();
Assert.assertEquals(8, options.size());

boolean encontrou = false;

for(WebElement option: options){
    if(option.getTest().equals("Mestrado")){
        encontrou = true;
    }
}

Assert.assertTrue(encontrou);
~~~
--

***
~~~java
// combo de múltipla escolha

WebElement elemento = driver.findElement(By.id("elementosForm:escolaridade"));

Select combo = new Select(elemento);

combo.selectByVisibleTest("Natacao");
combo.selectByVisibleTest("Corrida");
combo.selectByVisibleTest("O que eh esporte");

// verificar se foram marcadas 3 opções
List<WebElement> allSelectedOptions = combo.getAllSelectedOptions();
Assert.assertEquals(3, allSelectedOptions.size());

// desselecionar uma opção do combo de multipla escolha
// desmarcar uma opção do combo de multipla escolha
combo.deselectByVisibleText("Corrida");

~~~
--

***
~~~java
// interagir com botões
driver.findElement(By.id(null)).click;
~~~
--

***
~~~java
// link
driver.findELement(By.linkText("Voltar")).click();


~~~
--

***
~~~java
// Alert Simples
// o alert está externo a página

driver.findElement(By.id("alert").click();
// acima ocorreu a ação de clicar no botão
// ao clicar no botão foi exibido o alert com o botçao OK

Alert alerta = driver.switchTo().alert();

alert.accept();

Assert.assertEquals("Alert Simples". alert.getText());
~~~
--

***
~~~java
// Alert confirm
driver.findElement(By.id("alert").click();
// acima ocorreu a ação de clicar no botão
// ao clicar no botão foi exibido o alert confirm, ou seja, no alert há o botão cancelar e o botão OK

Alert alerta = driver.switchTo().alert();

alerta.accept();    // executa ação de confirmar o alert ou seja o mesmo que clicar no botão ok
alerta.dismisst();  // executa ação de cancelar  o alert ou seja o mesmo que clicar no botão cancelar
~~~
--

***
~~~java

// Alert prompt
driver.findElement(By.id("alert").click();
// acima ocorreu a ação de clicar no botão
// ao clicar no botão foi exibido o alert prompt, ou seja, no alert que há uma campo de texto e o botão OK

Alert alerta = driver.switchTo().alert();

alerta.sendKeys("12");
alert.accept();    // executa ação de confirmar o alert ou seja o mesmo que clicar no botão ok
//ou
alert.dismisst();  // executa ação de cancelar  o alert ou seja o mesmo que clicar no botão cancelar
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
aqui