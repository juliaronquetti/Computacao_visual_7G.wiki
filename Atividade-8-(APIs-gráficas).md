## Júlia Ronquetti Rodrigues - 10389531

Faça uma pesquisa sobre APIs gráficas e elabore um texto descrevendo os resultados da pesquisa.

O seu texto deve conter:

* Uma breve descrição da API gráfica que você selecionou para a pesquisa;
* Como a pipeline é documentada pelos desenvolvedores da API;
* Quais linguagens de shading (shaders) são suportadas pela API;
* Um exemplo de código que demonstra o uso da API (pode ser um "Hello, World!" gráfico – renderizar um triângulo na tela);
* Um exemplo de código de shader suportado pela API;
* A descrição de um exemplo de aplicação que usa a API.


OpenGL, assim como Direct3D ou Glide, é uma API (Application Programming Interface), termo usado para classificar uma biblioteca de funções específicas disponibilizadas para a criação e desenvolvimento de aplicativos em determinadas linguagens de programação. A OpenGL foi produzida com C e C++ em mente, mas pode ser utilizada para diversas outras com um alto nível de eficiência. OpenGL não é uma linguagem de programação, é uma poderosa e sofisticada API para criação de aplicações gráficas 2D e 3D.

A palavra pipeline é usada para descrever um processo que pode ter dois ou mais passos distintos. A figura mostra uma versão simplificada do pipeline OpenGL. Como uma aplicação faz chamadas às funções API OpenGL, os comandos são colocados em um buffer de comandos. Este buffer é preenchido com comandos, vértices, dados de textura, etc. Quando este buffer é "esvaziado", os comandos e dados são passados para o próximo estágio.

![image](https://github.com/juliaronquetti/Computacao_visual_7G/assets/82789071/6b4f1568-aa09-4d18-b830-ded51e6d5e3b)

A API Gráfica OpenGL suporta shaders escritos em GLSL (OpenGL Shading Language), é uma linguagem de alto nível, especificamente projetada para escrever shaders que podem ser executados diretamente pela GPU (Unidade de Processamento Gráfico), permitindo um controle detalhado sobre as operações gráficas como transformação de vértices, iluminação, texturização, entre outras.

Um exemplo de código Hello World que demonstra o uso da API:

![image](https://github.com/juliaronquetti/Computacao_visual_7G/assets/82789071/7252b4b7-6323-40e6-87c8-fd9aab1262e9)

Neste exemplo, é apresentado um dos componentes fundamentais de um programa de shaders em OpenGL: o Vertex Shader. O shader é escritos em GLSL (OpenGL Shading Language), a linguagem padrão para escrever shaders no ambiente OpenGL.

![image](https://github.com/juliaronquetti/Computacao_visual_7G/assets/82789071/2ac120b0-9ad5-40ff-af78-a122626fb2eb)

Um exemplo de aplicação que usa a API OpenGL é o simulador de Voo. Este tipo de software emprega a API para renderizar gráficos 3D realistas, essenciais para criar uma experiência imersiva de voo. Um simulador de voo usa OpenGL para criar um ambiente visualmente detalhado que simula a experiência de pilotar uma aeronave. A aplicação precisa renderizar paisagens, aeronaves, condições atmosféricas e vários outros elementos visuais complexos em tempo real.

## **Referências**
* https://www.tecmundo.com.br/video-game/872-o-que-e-opengl-.htm
* https://www.inf.pucrs.br/~manssour/OpenGL/Introducao.html
* https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_on_the_web/GLSL_Shaders
* https://www.badprog.com/c-opengl-hello-world
* https://www.youtube.com/watch?v=xZM8UJqN1eY
* https://www.khronos.org/registry/OpenGL/index_gl.php
* https://cs.lmu.edu/~ray/notes/flightsimulator/