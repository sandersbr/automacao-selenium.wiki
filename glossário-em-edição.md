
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


        try {
            driver = new ChromeDriver(); // abre o navegador

            // Verifica se há janelas abertas
            if (!driver.getWindowHandles().isEmpty()) {
                System.out.println("Navegador foi aberto com sucesso.");
            } else {
                System.out.println("Navegador não abriu corretamente.");
            }

            // driver.quit();
        } catch (Exception e) {
            System.out.println("Erro ao abrir o navegador: " + e.getMessage());
        }

        //verificar a url da janela aberta 
        String urlInicial = driver.getCurrentUrl();

        if (urlInicial.equals("data:,")) {
            System.out.println("Abriu com sucesso a navegador de internet(google chrome)");
        } else {
            System.out.println("erro");

            System.out.println("[OK] - Acessando a url informada");
        }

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
//Frames
driver.switchTo.frame("frame1");
driver.switchTo.defaultContent();

~~~
--

***
~~~java
//janela

// ao clicar no botão será exibida outra janela
driver.findELement(BY.id("buttonPopEasy")).click();
driver.switchTo().window("Popup");
driver.findElement(By.tagName("textarea")).sendKeys("Deu certo?");
driver.close();   // comando para fechar a janela atual que é a janela do popup. não estamos usando o quit pois ele fecharia o navegador com todas as janelas
//agora vamos voltar o foco para a janela corrente
driver.switchTo().window("");
driver.findElement(By.tagName("textarea")).sendKeys("e agora?");
~~~
--

***
~~~java
// WindowHandle 
// exemplo: janela sem nome
// WindowHandle é uma estrutura para gerenciar várias janelas
// WindowHandle está acessível diretamente no driver
// o driver possui um coleção de todas as janelas que ele está gerenciando

// neste exemplo vamos escrever na segunda janela, voltar para a primeira e escrever nela

System.out.println(driver.getWindowHandle());  // vai implimir                      2147483649
System.out.println(driver.getWindowHandles());  // vai implimir a coleção           2147483649, 2147483657

driver.switchTo().window((String) driver.getWindowHandles().toArray()[1]);  // lembre que a posição 1 é 0 e a posição 2 é 1
driver.findElement(null).sendKeys("Deu certo?");
driver.switchTo().window((String) driver.getWindowHandles().toArray()[0]);  // lembre que a posição 1 é 0 e a posição 2 é 1
driver.findElement(null).sendKeys("e agora?");
~~~
--

***
~~~java
@Before
public void setUp(){

    // insira o código que será executando antes de cada teste
    // por exemplo
    // se você pretende testar um cadastro você pode colocar aqui 
    // todo o código desde o apontamento do executável do driver até o acesso á página web que será testada  

}

//exemplo setUp ou inicializa
~~~
--

***
~~~java
@after
 public void tearDown(){

    // insira o código que será executando antes de cada teste
    // por exemplo
    // comando para fechar o navegador de internet
    driver.quit();
}

//tearDown ou finaliza
~~~
--

***
~~~java
// quando usar a anotações @before e @after 
// o webdriver tem que ser uma variavel global
//exemplo

public class teste {

    private WebDriver driver;

    @Before
    public void inicializa(){

    }
    
    @after
    public void finaliza(){

    }
}
~~~
--

***
~~~java

        // Espera implicita
        driver.manage().timeouts().implicitlyWait(7, TimeUnit.SECONDS);

~~~
--

***
~~~java
Vamos contextualizar o uso da espera explícita (explicit wait) no Selenium 3.4.0 com Java, explicando o porquê, o como e quando usá-la.

📌 O que é uma Espera Explícita?
No Selenium, a espera explícita é usada para aguardar que uma condição específica aconteça antes de prosseguir com a execução do teste. Ela é particularmente útil em aplicações web dinâmicas, onde elementos podem demorar para aparecer, se tornarem clicáveis, visíveis ou disponíveis para interação.

✅ Por que usar Espera Explícita?
Durante a automação de testes, é comum encontrar erros como:

NoSuchElementException

ElementNotVisibleException

ElementNotInteractableException

Esses erros geralmente ocorrem porque o Selenium tentou interagir com um elemento que ainda não estava pronto na tela.

A espera explícita resolve isso aguardando, por exemplo:

até que o elemento exista no DOM,

até que esteja visível,

até que esteja clicável.

🧪 Exemplo com WebDriverWait (Selenium 3.4.0)
java
Copiar
Editar
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class ExemploEsperaExplicita {
    public static void main(String[] args) {
        System.setProperty("webdriver.chrome.driver", "caminho/para/chromedriver.exe");
        WebDriver driver = new ChromeDriver();

        driver.get("https://exemplo.com");

        // Cria um WebDriverWait com tempo máximo de 10 segundos
        WebDriverWait wait = new WebDriverWait(driver, 10);

        // Espera até que o botão esteja clicável
        WebElement botao = wait.until(
            ExpectedConditions.elementToBeClickable(By.id("botaoSalvar"))
        );

        // Após a espera, clica no botão
        botao.click();

        driver.quit();
    }
}
🧠 Quando usar a Espera Explícita?
Use espera explícita quando:

O elemento leva um tempo para aparecer ou ficar clicável.

Há animações, AJAX ou carregamento dinâmico na página.

Um alerta, modal ou conteúdo é carregado após uma ação.

🔍 Principais condições do ExpectedConditions
visibilityOfElementLocated(By locator)

elementToBeClickable(By locator)

presenceOfElementLocated(By locator)

textToBePresentInElementLocated(By locator, "texto")

frameToBeAvailableAndSwitchToIt(By locator)


~~~
--

***
~~~java
#### espere até o usuário pressionar ENTER

// Espera até o usuário pressionar ENTER
        Scanner scanner = new Scanner(System.in);
        scanner.nextLine();

Explicação:
Scanner scanner = new Scanner(System.in);: cria um scanner para ler a entrada do teclado.

scanner.nextLine();: aguarda até o usuário pressionar ENTER.

Esse recurso é útil para dar tempo de visualizar o navegador aberto antes que ele se feche.



// Espera o ENTER
        System.in.read();



📌 Diferenças entre "System.in.read()" e "Scanner.nextLine()":

Método | Bloqueia até... | Permite ler outras entradas depois? | Mais simples para...
-- | -- | -- | --
System.in.read() | Um byte/ENTER | Não muito prático para múltiplas | Simples "pause"
Scanner.nextLine() | ENTER | Sim, pode ler várias entradas | Entradas de texto




~~~
--

***
~~~java
aqui
~~~
--

***
~~~java
        // Localiza o submenu (que só aparece após o hover)
        WebElement subMenu = driver.findElement(By.id("submenu_convenio_bancario"));

        // Cria a instância do Actions
        Actions actions = new Actions(driver);

        // Realiza o hover no menu e clica no submenu
        actions.moveToElement(menuPrincipal).pause(1000).click(subMenu).build().perform();


A classe Actions do Selenium WebDriver é utilizada para simular interações mais avançadas com o usuário, como movimentos do mouse, cliques duplos, arrastar e soltar, e principalmente passar o mouse (hover) em menus — algo comum em aplicações com componentes como o RichFaces.

Abaixo está um exemplo básico de como usar a classe Actions com Selenium 3.4.0 e Java para simular um hover + clique em um menu oculto:


🛠 Dicas importantes:
O método .pause(1000) dá um tempo para o submenu aparecer (1 segundo = 1000 ms). Em alguns casos, pode ser substituído por WebDriverWait com ExpectedConditions.visibilityOf(...).

Se o submenu não for clicável diretamente, talvez você precise clicar com JavaScriptExecutor ou usar a classe Robot.

Caso use RichFaces, os componentes são carregados dinamicamente, então use esperas explícitas.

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