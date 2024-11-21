<html>
<style>
  table, td, th {border:1px solid black}
</style>
</html>

O HTML dispõe de um atributo que disponibiliza teclas de atalho para serem executadas pelo browser. É o atributo `accesskey`:

```html
<a href="/" accesskey="i" title="ir a página inicial do sítio Web">
   início
</a>
```

Ao usarmos o atributo `accesskey´, a tecla de atalho é automaticamente reconhecida pelo browser. Mas, cada browser tem a sua própria forma de executar uma tecla de atalho. Para além disso, o mesmo browser tem formas diferentes de executar teclas de atalho em diferentes sistemas operativos.

<table border="1">
<caption>How to execute an accesskey in a Browser?</caption>
  <tbody>
    <tr>
      <th></th>
      <th>Windows</th>
      <th>Linux</th>
      <th>Mac</th>
    </tr>
    <tr>
      <th>Firefox</th>
      <td colspan="2"><kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd><em>key</em></kbd></td>
      <td>
        <kbd>Control</kbd> + <kbd>Option</kbd> +
        <kbd><em>key</em></kbd> or <kbd>Control</kbd> + <kbd>Alt</kbd> +
        <kbd><em>key</em></kbd>
      </td>
    </tr>
    <tr>
      <th>MS Edge</th>
      <td rowspan="2"><kbd>Alt</kbd> + <kbd><em>key</em></kbd></td>
      <td rowspan="2">
        <kbd>Control</kbd> + <kbd>Option</kbd> + <kbd><em>key</em></kbd><br>or <kbd>Control</kbd> + <kbd>Option</kbd> + <kbd>Shift</kbd> +
        <kbd><em>key</em></kbd>
      </td>
      <td rowspan="2"><kbd>Control</kbd> + <kbd>Option</kbd> + <kbd><em>key</em></kbd></td>
    </tr>
    <tr>
      <th>Google Chrome</th>
    </tr>
    <tr>
      <th>Safari</th>
      <td colspan="2">n/a</td>
      <td><kbd>Control</kbd> + <kbd>Option</kbd> + <kbd><em>key</em></kbd></td>
    </tr>
    <tr>
      <th>Opera</th>
      <td colspan="2"><kbd>Alt</kbd> + <kbd><em>key</em></kbd></td>
      <td><kbd>Control</kbd> + <kbd>Alt</kbd> + <kbd><em>key</em></kbd></td>
    </tr>
  </tbody>
</table>

Geralmente a diversidade com que os diferentes Browsers executam uma tecla de atalho, leva os developers a tentarem simplificar a execução do atalho para uma função a, rigorosamente, uma tecla.

É o que leva o Youtube a criar as suas próprias teclas de atalho desalinhadas com a linguagem HTML.

Assim, as teclas de atalho disponíveis no Youtube são:

- Reproduzir (k)
- Seguinte (SHIFT+n)
- Desativar som (m)
- Legendas (c)
- Minileitor (i)
- Modo de cinema (t)
- Ecrã inteiro (f)

Ao desalinhar a tecla de atalho com o HTML, faz com que o programador tenha de se preocupar com a atribuição:

- da semântica do elemento (i.e. dizer às tecnologias de apoio de que o elemento tem uma tecla de atalho e de qual é a tecla de atalho;
- colocar o Browser à escuta do pressionar dessa tecla;
- definir a ação que deve ser executada assim que a tecla seja pressionada;
- definir exceções à execução da ação. Por exemplo, quando a tecla é invodada de dentro de um campo de edição, a escuta deve ser ignorada.

Exemplo do Botão Reproduzir (k)

```html
<button 
  class="ytp-play-button ytp-button"
  aria-keyshortcuts="k"
  data-title-no-tooltip="Reproduzir"
  aria-label="Reproduzir atalho de teclado k"
  title="Reproduzir (k)">
    <svg height="100%" version="1.1" viewBox="0 0 36 36" width="100%">
      <use class="ytp-svg-shadow" xlink:href="#ytp-id-140"></use>
      <path class="ytp-svg-fill" d="M 12,26 18.5,22 18.5,14 12,10 z M 18.5,22 25,18 25,18 18.5,14 z" id="ytp-id-140"></path>
    </svg>
</button>
```  

O nome acessível do botão vai buscá-lo ao aria-label:
![imagem](https://github.com/user-attachments/assets/5d21bdf9-1e42-4cd2-93e6-339cbef08a0b)

Para dar conhecimento à tecnologia de apoio de quais são as teclas de atalho que estão disponíveis:
![imagem](https://github.com/user-attachments/assets/a023f8fb-9864-4439-afaa-2daf0c605b8d)

O comportamento estará definido na linguagem de programação (p.e. Javascript)
