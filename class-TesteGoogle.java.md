~~~java
import org.junit.Assert;
import org.junit.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class TesteGoogle {
	
	@Test
	public void teste() {
		
		WebDriver driver = new ChromeDriver();
		//driver.manage().window().setPosition(new Point(0, 0));
		//driver.manage().window().setSize(new Dimension(700, 700));
		driver.manage().window().maximize();
		driver.get("https://www.google.com");
		Assert.assertEquals("Google",driver.getTitle());
		//driver.close();
		driver.quit();
		
	}

}
~~~