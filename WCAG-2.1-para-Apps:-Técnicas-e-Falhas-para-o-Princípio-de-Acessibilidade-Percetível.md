4 Diretrizes, 29 Critérios de Sucesso

## Técnicas suficientes e falhas

O meu desenvolvimente web ou aplicacional está ou não a cumprir os 50 critérios de sucesso? Responder a esta questão não parece um exercício difícil. Ele torna-se mais difícil quando percebemos que entre o texto dos critérios de sucesso e o pragmatismo do desenvolvimento há um iato significativo de interpretação.  

A enumeração dos Critérios de Sucesso é feita nas WCAG de forma abstrata, bastante genérica e abrangente de forma a aplicar-se ao maior número de situações, agnóstica às tecnologias usadas e resistente ao tempo, evitando atualizações frequentes.


Apresenta-se a seguir um conjunto de técnicas consideradas suficientes para cumprir os Critérios de Sucesso que fazem parte das WCAG 2.1 do W3C/WAI. Também se apresenta um conjunto de falhas que, caso ocorram, levam ao incumprimento do respetivo Critério de Sucesso.   

### Critério de Sucesso 1.1.1 Conteúdo não Textual (nível A) - [ver definição do Critério de Sucesso 1.1.1](https://www.acessibilidade.gov.pt/wcag/#text-alternatives#x1-1-1-non-text-content)

#### Situação A - Se uma descrição curta pode servir o mesmo propósito e apresenta a mesma informação que o conteúdo não textual:

- [G94: Providing short text alternative for non-text content that serves the same purpose and presents the same information as the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G94.html)

Técnicas para texto alternativo curto:

- [G94: Providing short text alternative for non-text content that serves the same purpose and presents the same information as the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G94.html)
- [ARIA6: Using aria-label to provide labels for objects](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA6.html)
- [ARIA10: Using aria-labelledby to provide a text alternative for non-text content](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA10.html)
- [G196: Using a text alternative on one item within a group of images that describes all items in the group](https://www.w3.org/WAI/WCAG21/Techniques/general/G196.html)
- [H2: Combining adjacent image and text links for the same resource](https://www.w3.org/WAI/WCAG21/Techniques/html/H2.html)
- [H35: Providing text alternatives on applet elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H35.html)
- [H37: Using alt attributes on img elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H37.html)
- [H53: Using the body of the object element](https://www.w3.org/WAI/WCAG21/Techniques/html/H53.html)
- [H86: Providing text alternatives for ASCII art, emoticons, and leetspeak](https://www.w3.org/WAI/WCAG21/Techniques/html/H86.html)

#### Situação B

- [G95: Providing short text alternatives that provide a brief description of the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G95.html)

Técnicas para texto alternativo curto:

- [ARIA6: Using aria-label to provide labels for objects](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA6.html)
- [ARIA10: Using aria-labelledby to provide a text alternative for non-text content](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA10.html)
- [G196: Using a text alternative on one item within a group of images that describes all items in the group](https://www.w3.org/WAI/WCAG21/Techniques/general/G196.html)
- [H2: Combining adjacent image and text links for the same resource](https://www.w3.org/WAI/WCAG21/Techniques/html/H2.html)
- [H35: Providing text alternatives on applet elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H35.html)
- [H37: Using alt attributes on img elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H37.html)
- [H53: Using the body of the object element](https://www.w3.org/WAI/WCAG21/Techniques/html/H53.html)
- [H86: Providing text alternatives for ASCII art, emoticons, and leetspeak](https://www.w3.org/WAI/WCAG21/Techniques/html/H86.html)

Técnicas para texto alternativo longo:

- [ARIA15: Using aria-describedby to provide descriptions of images](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA15.html)
- [G73: Providing a long description in another location with a link to it that is immediately adjacent to the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G73.html)
- [G74: Providing a long description in text near the non-text content, with a reference to the location of the long description in the short description](https://www.w3.org/WAI/WCAG21/Techniques/general/G74.html)
- [G92: Providing long description for non-text content that serves the same purpose and presents the same information](https://www.w3.org/WAI/WCAG21/Techniques/general/G92.html)
- [H45: Using longdesc](https://www.w3.org/WAI/WCAG21/Techniques/html/H45.html)
- [H53: Using the body of the object element](https://www.w3.org/WAI/WCAG21/Techniques/html/H53.html)

#### Situação C

[G82: Providing a text alternative that identifies the purpose of the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G82.html)

Text alternative techniques for controls and input:

- [ARIA6: Using aria-label to provide labels for objects](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA6.html)
- [ARIA9: Using aria-labelledby to concatenate a label from several text nodes](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA9.html)
- [H24: Providing text alternatives for the area elements of image maps](https://www.w3.org/WAI/WCAG21/Techniques/html/H24.html)
- [H30: Providing link text that describes the purpose of a link for anchor elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H30.html)
- [H36: Using alt attributes on images used as submit buttons](https://www.w3.org/WAI/WCAG21/Techniques/html/H36.html)
- [H44: Using label elements to associate text labels with form controls](https://www.w3.org/WAI/WCAG21/Techniques/html/H44.html)
- [H65: Using the title attribute to identify form controls when the label element cannot be used](https://www.w3.org/WAI/WCAG21/Techniques/html/H65.html)

#### Situação D

- [ARIA6: Using aria-label to provide labels for objects](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA6.html)
- [ARIA9: Using aria-labelledby to concatenate a label from several text nodes](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA9.html)
- [H24: Providing text alternatives for the area elements of image maps](https://www.w3.org/WAI/WCAG21/Techniques/html/H24.html)
- [H30: Providing link text that describes the purpose of a link for anchor elements](https://www.w3.org/WAI/WCAG21/Techniques/html/H30.html)
- [H36: Using alt attributes on images used as submit buttons](https://www.w3.org/WAI/WCAG21/Techniques/html/H36.html)
- [H44: Using label elements to associate text labels with form controls](https://www.w3.org/WAI/WCAG21/Techniques/html/H44.html)
- [H65: Using the title attribute to identify form controls when the label element cannot be used](https://www.w3.org/WAI/WCAG21/Techniques/html/H65.html)
- [G100: Providing a short text alternative which is the accepted name or a descriptive name of the non-text content](https://www.w3.org/WAI/WCAG21/Techniques/general/G100.html)

#### Situação E

- [G143: Providing a text alternative that describes the purpose of the CAPTCHA ](https://www.w3.org/WAI/WCAG21/Techniques/general/G143.html)AND [G144: Ensuring that the Web Page contains another CAPTCHA serving the same purpose using a different modality](https://www.w3.org/WAI/WCAG21/Techniques/general/G144.html)

#### Situação F

- [C9: Using CSS to include decorative images](https://www.w3.org/WAI/WCAG21/Techniques/css/C9.html)
- [H67: Using null alt text and no title attribute on img elements for images that AT should ignore](https://www.w3.org/WAI/WCAG21/Techniques/html/H67.html)

### Falhas

- [F3: Failure of Success Criterion 1.1.1 due to using CSS to include images that convey important information](https://www.w3.org/WAI/WCAG21/Techniques/failures/F3.html)
- [F13: Failure of Success Criterion 1.1.1 and 1.4.1 due to having a text alternative that does not include information that is conveyed by color differences in the image](https://www.w3.org/WAI/WCAG21/Techniques/failures/F13.html)
- [F20: Failure of Success Criterion 1.1.1 and 4.1.2 due to not updating text alternatives when changes to non-text content occur](https://www.w3.org/WAI/WCAG21/Techniques/failures/F20.html)
- [F30: Failure of Success Criterion 1.1.1 and 1.2.1 due to using text alternatives that are not alternatives (e.g., filenames or placeholder text)](https://www.w3.org/WAI/WCAG21/Techniques/failures/F30.html)
- [F38: Failure of Success Criterion 1.1.1 due to not marking up decorative images in HTML in a way that allows assistive technology to ignore them](https://www.w3.org/WAI/WCAG21/Techniques/failures/F38.html)
- [F39: Failure of Success Criterion 1.1.1 due to providing a text alternative that is not null (e.g., alt="spacer" or alt="image") for images that should be ignored by assistive technology](https://www.w3.org/WAI/WCAG21/Techniques/failures/F39.html)
- [F65: Failure of Success Criterion 1.1.1 due to omitting the alt attribute or text alternative on img elements, area elements, and input elements of type "image"](https://www.w3.org/WAI/WCAG21/Techniques/failures/F65.html)
- [F67: Failure of Success Criterion 1.1.1 and 1.2.1 due to providing long descriptions for non-text content that does not serve the same purpose or does not present the same information](https://www.w3.org/WAI/WCAG21/Techniques/failures/F67.html)
- [F71: Failure of Success Criterion 1.1.1 due to using text look-alikes to represent text without providing a text alternative](https://www.w3.org/WAI/WCAG21/Techniques/failures/F71.html)
- [F72: Failure of Success Criterion 1.1.1 due to using ASCII art without providing a text alternative](https://www.w3.org/WAI/WCAG21/Techniques/failures/F72.html)

## 1.2.1

## 1.2.2

## 1.2.3

## 1.2.4

## 1.2.5

## 1.2.6

## 1.2.7

## 1.2.8

## 1.2.9

## 1.3.1

## 1.3.2

## 1.3.3

## 1.3.4

## 1.3.5

## 1.3.6

## 1.4.1

## 1.4.2

## 1.4.3

## 1.4.4

## 1.4.5

## 1.4.6

## 1.4.7

## 1.4.8

## 1.4.9

## 1.4.10

## 1.4.11

## 1.4.12

## 1.4.13

