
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
//ou
System.setPrperty();
ou
System.setPrperty();

~~~
--

***
~~~java
// instanciar o navegador de intenet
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


❌ Para encerrar o processo do chromedriver:

taskkill /F /IM chromedriver.exe


❌ Para encerrar o processo do chrome (usado nos testes automatizados):

taskkill /F /IM chrome.exe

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