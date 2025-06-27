~~~java
import java.util.List;

import org.junit.Assert;
import org.junit.Test;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.Select;

public class TesteCadastro {
	
	@Test
	public void deveRealizarCadastroComSucesso() {
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");
		
		
		driver.findElement(By.id("elementosForm:nome")).sendKeys("Anderson");		// campo nome								// id="elementosForm:nome"
		driver.findElement(By.id("elementosForm:sobrenome")).sendKeys("Silva");		// campo sobrenome							// id="elementosForm:sobrenome"
		driver.findElement(By.id("elementosForm:sexo:0")).click(); 					// campo sexo	(opção: Masculino) 			// id="elementosForm:sexo:0", "elementosForm:sexo:1"// masculinho						//driver.findElement(By.id("elementosForm:sexo:1")); // feminino
		driver.findElement(By.id("elementosForm:comidaFavorita:0")).click();		// qual sua comida favorita (opção: carne)	// id="elementosForm:comidaFavorita:0"
		
		//driver.findElement(By.id("elementosForm:comidaFavorita:1"));				// frango		id="elementosForm:comidaFavorita:1"
		driver.findElement(By.id("elementosForm:comidaFavorita:2")).click();	// pizza		id="elementosForm:comidaFavorita:2"
		//driver.findElement(By.id("elementosForm:comidaFavorita:3"));			// vegetariano	id="elementosForm:comidaFavorita:3"

		
		//escolaridade
		WebElement element = driver.findElement(By.id("elementosForm:escolaridade"));
		Select combobox = new Select(element);
		List<WebElement> options = combobox.getOptions();
		int size = options.size();
		System.out.println(size);
		
		boolean opcaoEncontrada = false;
		String escolaridadeSelecionada = "";
		for (WebElement option : options) {
			System.out.println(option.getText());
			if(option.getText().equals("Superior")) {
				opcaoEncontrada = true;
				escolaridadeSelecionada = option.getText();
				break;
			}							
		}
		combobox.selectByVisibleText(escolaridadeSelecionada);
		Assert.assertTrue(opcaoEncontrada);
		
		
		//pratica esportes
		element = driver.findElement(By.id("elementosForm:esportes"));
		combobox = new Select(element);
		options = combobox.getOptions();
		size = options.size();
		System.out.println(size);
		
		opcaoEncontrada = false;
		String esporteSelecionado = "";
		for (WebElement option : options) {
			System.out.println(option.getText());
			if(option.getText().equals("O que eh esporte?")) {
				opcaoEncontrada = true;
				esporteSelecionado = option.getText();
				break;
			}							
		}
		combobox.selectByVisibleText(esporteSelecionado);
		Assert.assertTrue(opcaoEncontrada);
		
		
		//cadastrar
		WebElement botaoCadastrar = driver.findElement(By.id("elementosForm:cadastrar"));
		System.out.println(botaoCadastrar.getText());
		botaoCadastrar.click();
		
		Assert.assertEquals("Cadastrado!", driver.findElement(By.xpath("//*[@id=\"resultado\"]//span")).getText()); // cadastrado
		Assert.assertEquals("Anderson", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[1]//span")).getText()); // nome
		Assert.assertEquals("Silva", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[2]//span")).getText()); // sobrenome
		Assert.assertEquals("Masculino", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[3]//span")).getText()); // sexo
		Assert.assertEquals("Carne Pizza", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[4]//span")).getText()); // comida
		Assert.assertEquals("superior", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[5]//span")).getText()); // escolaridade
		Assert.assertEquals("O que eh esporte?", driver.findElement(By.xpath("//*[@id=\"resultado\"]//div[6]//span")).getText()); // esportes
		System.out.println("Fim");		
		
	}
	
	@Test
	public void deveValidarNomeObrigatório() {
		
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");		
		
		driver.findElement(By.id("elementosForm:cadastrar")).click();
		Alert alert = driver.switchTo().alert();
		Assert.assertEquals("Nome eh obrigatorio", alert.getText());				
		
	}
	
	@Test
	public void deveValidarSobrenomeObrigatório() {
		
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");		
		
		driver.findElement(By.id("elementosForm:nome")).sendKeys("Nome qualquer");
		driver.findElement(By.id("elementosForm:cadastrar")).click();
		Alert alert = driver.switchTo().alert();
		Assert.assertEquals("Sobrenome eh obrigatorio", alert.getText());				
		
	}
	
	@Test
	public void deveValidarSexoObrigatório() {
		
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");		
		
		driver.findElement(By.id("elementosForm:nome")).sendKeys("Nome qualquer");
		driver.findElement(By.id("elementosForm:sobrenome")).sendKeys("Sobrenome qualquer");
		driver.findElement(By.id("elementosForm:cadastrar")).click();
		Alert alert = driver.switchTo().alert();
		Assert.assertEquals("Sexo eh obrigatorio", alert.getText());				
		
	}
	
	@Test
	public void deveValidarComidaVegetariana() {
		
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");		
		
		driver.findElement(By.id("elementosForm:nome")).sendKeys("Nome qualquer");
		driver.findElement(By.id("elementosForm:sobrenome")).sendKeys("Sobrenome qualquer");
		driver.findElement(By.id("elementosForm:sexo:1")).click();
		driver.findElement(By.id("elementosForm:comidaFavorita:0")).click();
		driver.findElement(By.id("elementosForm:comidaFavorita:3")).click();
		driver.findElement(By.id("elementosForm:cadastrar")).click();
		Alert alert = driver.switchTo().alert();
		Assert.assertEquals("Tem certeza que voce eh vegetariano?", alert.getText());				
		
	}
	
	@Test
	public void deveValidarEsportistaIndeciso() {
		
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("file:///"+System.getProperty("user.dir")+"/src/main/resources/componentes.html");		
		
		driver.findElement(By.id("elementosForm:nome")).sendKeys("Nome qualquer");
		driver.findElement(By.id("elementosForm:sobrenome")).sendKeys("Sobrenome qualquer");
		driver.findElement(By.id("elementosForm:sexo:1")).click();
		driver.findElement(By.id("elementosForm:comidaFavorita:0")).click();
		Select combo = new Select(driver.findElement(By.id("elementosForm:esportes")));
		combo.selectByVisibleText("Karate");
		combo.selectByVisibleText("O que eh esporte?");
		driver.findElement(By.id("elementosForm:cadastrar")).click();
		Alert alert = driver.switchTo().alert();
		Assert.assertEquals("Voce faz esporte ou nao?", alert.getText());				
		
	}	


}

~~~