# História
Teve seu primeiro commit em 20/09/2017 por Bárbara Almeida. O módulo foi criado para suprir a necessidade de se controlar robôs com duas rodas através do teclado. Foi pensado para rodar tanto com simulações como com robôs reais, por isso, este publica os valores em tópicos no ROS.

Posteriormente, fez-se necessário funcionar também com manetes de video-games objetivando melhor interação com o público durante feiras e amostras da Autobotz. Esta adaptação teve seu primeiro commit em 14/12/2017 por Victor Castro.

Atualmente (Janeiro de 2018) o módulo está concluído.

# Implementação
A linguagem utilizada é Python 2.7. Não foi determinada a quantidade máxima de robôs sendo controlados ao mesmo tempo. Desde que o arquivo yaml esteja configurado corretamente, este módulo deve atender a demanda da maioria dos projetos.

## Bibliotecas
* PyQt4: Interface gráfica e _input_ com teclado
* pygame: _Input_ com _joystick_ (manete de video-game USB)
* rospy: Integração com ROS
* numpy: Processamento de _arrays_

## Funcionamento
A biblioteca PyQt4 possui as definições _keyPressEvent_ e _keyReleaseEvent_ que são executadas de acordo com o pressionar das teclas do teclado. No código, elas são redefinidas para se calcular a velocidade de cada roda de um robô a cada alteração nas teclas. Recomenda-se a leitura da documentação do PyQt4 para melhor entendimento destes gatilhos: [QWidget Class](http://doc.qt.io/archives/qt-4.8/qwidget.html#keyPressEvent).

Infelizmente não foram encontrados gatilhos nesta biblioteca que funcionem com _joysticks_, portanto, tornou-se necessário utilizar a biblioteca _pygame_. Utiliza-se também um _thread_ com um _timer_ (ou seja, um tipo de _loop_) para se atualizar a posição dos eixos dos _joysticks_. Leitura recomendada: [pygame.joystick](http://pygame.org/docs/ref/joystick.html).

No arquivo _MainWindow.py_ está implementado a leitura do arquivo yaml e a chamada dos algoritmos que tratam do teclado (classe _SubWindow_) e dos algoritmos que tratam dos _joysticks_ (classe _SubWindowGamepad_). Para cada robô, um objeto de sua determinada classe é criado.