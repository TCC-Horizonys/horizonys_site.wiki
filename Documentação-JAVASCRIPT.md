## Descrição do Código — Controle de Slides em JAVASCRIPT
<img width="870" height="664" alt="image" src="https://github.com/user-attachments/assets/1c1cd847-3fd8-4f2b-816e-b63a9861d2a0" />
<br>
<br>
Este script implementa um carrossel simples de slides usando JavaScript. Ele identifica todos os elementos com a classe .slide, controla qual slide está ativo e permite navegar entre eles usando botões com as classes .next e .prev. 

<br>

### Como funciona:

<b>currentSlide</b> guarda o índice do slide atual. 

<b>slides</b> é a lista de todos os slides presentes na página. 

<b>totalSlides</b> armazena o total de slides. 

### A função updateSlide(newIndex): 

Remove a classe <b>active</b> do slide atual. 

Calcula qual será o próximo slide. 

Adiciona a classe <b>active</b> ao novo slide.

### Os botões .next e .prev recebem um listener de clique:

<b>.next</b> avança para o próximo slide.

<b>.prev</b> volta um slide.
