O observer consiste em um padrão de projeto de software que determina uma dependência entre objetos. Nesse sentido, quando um objeto modifica o seu estado, aqueles que dependem dele são atualizados de maneira automática. Além disso, esse padrão é também chamado Event Generator, dependents ou Publisher-Subscriber.

Na figura abaixo, é possível visualizar a dinâmica do padrão observer.

![](http://i68.tinypic.com/25g89q9.png)

Nessa ilustração existem dois personagens, o observer e o observable. O comportamento nesse tipo de padrão se dá de maneira que quando são feitas modificações no observer, o observable é automaticamente notificado e atualizado.