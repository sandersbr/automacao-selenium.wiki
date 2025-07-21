# 📘 ExpectedConditions – Referência Rápida (Selenium 3.4.0)

## ✅ Visibilidade e Presença

| Método                                                      | Descrição                                                                 |
|-------------------------------------------------------------|---------------------------------------------------------------------------|
| `presenceOfElementLocated(By locator)`                     | Elemento existe no DOM (não precisa estar visível)                        |
| `visibilityOfElementLocated(By locator)`                   | Elemento está presente e visível na tela                                  |
| `visibilityOf(WebElement element)`                         | Elemento específico está visível                                          |
| `invisibilityOfElementLocated(By locator)`                 | Elemento está ausente ou invisível                                        |
| `invisibilityOf(WebElement element)`                       | Elemento passado está invisível                                           |
| `invisibilityOfElementWithText(By locator, String text)`   | Elemento está invisível ou não contém o texto especificado                |
| `stalenessOf(WebElement element)`                          | Elemento foi removido do DOM                                              |

## ✅ Interação e Estado

| Método                                                      | Descrição                                                                 |
|-------------------------------------------------------------|---------------------------------------------------------------------------|
| `elementToBeClickable(By locator)`                         | Elemento visível e habilitado para clique                                 |
| `elementToBeClickable(WebElement element)`                 | Idem, mas com WebElement direto                                           |
| `textToBePresentInElementLocated(By locator, String text)` | Aguarda até o texto estar presente no elemento localizado                 |
| `textToBePresentInElement(WebElement element, String text)`| Aguarda até o texto estar presente no WebElement                          |
| `textToBePresentInElementValue(By locator, String text)`   | Aguarda até o `value` conter o texto especificado                         |
| `elementSelectionStateToBe(WebElement, boolean selected)`  | Verifica se o elemento está ou não selecionado                            |
| `elementToBeSelected(By locator)`                          | Verifica se o elemento está selecionado                                   |
| `attributeToBe(By locator, String attr, String value)`     | Aguarda até que o atributo tenha o valor especificado                     |

## ✅ Título e Navegação

| Método                        | Descrição                                      |
|-------------------------------|------------------------------------------------|
| `titleIs(String title)`       | Espera título exato da página                 |
| `titleContains(String title)` | Espera parte do título                        |
| `urlContains(String urlPart)` | Espera a URL conter determinado texto         |

## ✅ Alertas, Frames e Janelas

| Método                                          | Descrição                                                   |
|-------------------------------------------------|--------------------------------------------------------------|
| `alertIsPresent()`                              | Espera até que um alerta esteja presente                     |
| `frameToBeAvailableAndSwitchToIt(By locator)`   | Espera frame e troca para ele                                |
| `frameToBeAvailableAndSwitchToIt(String id)`    | Idem, com id/nome                                            |
| `frameToBeAvailableAndSwitchToIt(int index)`    | Idem, com índice                                             |
| `numberOfWindowsToBe(int number)`               | Espera o número de janelas (abas) ser igual ao especificado  |

## ✅ Outros

| Método                                         | Descrição                                                   |
|-----------------------------------------------|--------------------------------------------------------------|
| `numberOfElementsToBe(By locator, int count)`  | Espera exatamente `count` elementos localizados              |
