## Júlia Ronquetti Rodrigues - 10389531

Faça uma pesquisa sobre a técnica de toon/cel shading e escreva um resumo sobre como essa técnica funciona.

Além da descrição da técnica, inclua em seu resumo:
* As semelhanças e diferenças entre o toon/cel shading e o Gouraud shading e Phong shading.
* Inclua imagens que mostrem modelos 3D renderizados usando toon/cel shading.
* Inclua imagens que comparem o toon/cel shading com Gouraud/Phong shading.


O Toon Shading, também conhecido como Cel Shading, é uma técnica de renderização gráfica que simula a aparência de desenhos animados tradicionais. Em vez de tentar imitar o realismo fotográfico, o Toon Shading enfatiza bordas fortes, cores planas e sombreamento contrastante, criando um visual estilizado e expressivo.
A técnica surgiu na década de 1920 com a animação em celulose, onde cada quadro era desenhado à mão em uma folha transparente ("cel"). As áreas sombreadas eram pintadas com cores escuras, enquanto as áreas iluminadas eram deixadas em branco ou com cores mais claras. Essa técnica manual influenciou o desenvolvimento do Toon Shading em computação gráfica, buscando replicar a estética dos desenhos animados clássicos

O Toon Shading funciona através da aplicação de algoritmos de renderização que identificam as bordas e faces de um objeto 3D. Em seguida, essas informações são usadas para aplicar cores e sombreamento de forma estilizada:

* Bordas: As bordas dos objetos são destacadas com cores escuras, criando um efeito de contorno nítido e definido. Isso ajuda a destacar a forma do objeto e a dar uma sensação de profundidade à cena.
* Faces: As faces dos objetos são preenchidas com cores planas, geralmente sem gradientes ou texturas. A escolha das cores é crucial para transmitir a iluminação e a textura do material do objeto.
* Sombreamento: O sombreamento é aplicado de forma contrastante, com áreas iluminadas recebendo cores mais claras e áreas em sombra recebendo cores mais escuras. Isso cria um efeito de profundidade e volume, além de destacar detalhes importantes do objeto.

Toon shading, também conhecido como cel shading, é uma técnica de renderização que simula o estilo de desenho animado, utilizando áreas de cor sólida e contornos bem definidos, resultando em um visual artístico e não realista. Essa técnica é frequentemente usada em videogames e animações para criar um efeito estilizado.

Gouraud shading, por outro lado, suaviza a aparência de superfícies poligonais interpolando a iluminação nos vértices dos polígonos. Isso resulta em gradientes suaves de cor e luz entre os vértices, sendo menos computacionalmente intensivo e amplamente utilizado em gráficos de tempo real, como em videogames.

Phong shading oferece uma renderização ainda mais precisa, interpolando as normais das superfícies e calculando a iluminação para cada pixel individualmente. Isso produz reflexos especulares mais realistas e superfícies mais suaves, embora seja mais intensivo em termos de cálculo comparado ao Gouraud shading.

![image](https://github.com/juliaronquetti/Computacao_visual_7G/assets/82789071/ed90b7a0-e9e4-4a7f-aa52-3ed7cb3b56c9)
![image](https://github.com/juliaronquetti/Computacao_visual_7G/assets/82789071/b6fcac4e-bc5a-4b7b-99ee-e379275b45fb)



## **Referências**
* https://docs.unity3d.com/Packages/com.unity.toonshader@0.6/manual/index.html
* https://tecnoblog.net/responde/o-que-e-cel-shading/
* https://www.geeksforgeeks.org/phong-shading-computer-graphics/
* https://blender.stackexchange.com/questions/219116/how-to-make-a-gouraud-shading-material
* https://knoow.net/ciencinformtelec/informatica/cel-shading/