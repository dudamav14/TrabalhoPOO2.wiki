# Padrões usados
* Fachada
* Factory
* Decorator
* Observer
* Strategy


## Fachada
Será usada como interface de comunicação, escondendo a complexidade de implementação do código; 

```java
public void fazerPedido(List<Cliente> clientes, List<List<Integer>> adicionaisClientes) {
        Obs g = new Garcom();
        for (int i = 0; i < clientes.size(); i++) {
            addObserver(g);
            System.out.println("--------------------");
            Cliente cliente = clientes.get(i);
            List<Integer> pedidos = cliente.getPedidos();
            List<Integer> adicionais = adicionaisClientes.get(i);
            for (int j = 0; j < pedidos.size(); j++) {
                Integer pedido = pedidos.get(j);
                Integer adicional = adicionais.get(j);
                Hamburguer h = fabrica.hamburguerFactory(pedido);
                h.setPreco(0.0);
                if (adicional == 1) {
                    Decorator d = new MaisCarne(h);
                    d.adicionais();
                } else if (adicional == 2) {
                    Decorator d = new MaisOvo(h);
                    d.adicionais();
                }
                h.preparar();
                //total += h.getPreco();
            }
            notifyObserver();
            removeObserver(g);
        }
    }
```



## Factory
Usado para fazer as instâncias de cada tipo de hambúrguer pedido;

```java
package Factory;
public class HamburguerFactory {
    public Hamburguer hamburguerFactory(int hamburguer){
        if(hamburguer ==  1){
            return new XBacon();
        }else if(hamburguer == 2){
            return new XBurguer();
        }
        else if(hamburguer == 3){
            return new XSalada();
        }else{
            return null;
        }
        
    }
}
```

## Decorator
Usado para fazer alterações nos ingredientes do Hambúrguer caso necessário;

O código a seguir faz a adição de mais uma carne para o hambúrguer:


```java
package Decorator;
import Factory.Hamburguer;

public class MaisCarne implements Decorator{
    private Hamburguer h;
    public MaisCarne(Hamburguer h){
        this.h = h;
    }
    @Override
    public void adicionais() {
        System.out.println("Adicional de carne");
        h.setPreco(4.0);
    }
}
```


## Oberserver
Notifica o Cliente quando seu pedido estiver pronto através de uma classe chamada "GARÇOM";

```java
package Observer;
import Strategy.Strategy;

public class Garcom implements Obs{
    public void update(Strategy s, double t) {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("Pedido pronto!");
        s.formaDePagamento(t);
    }
}
```
## Strategy
Usado para selecionar o método de pagamento

```java
package Strategy;
public class StategyPix implements Strategy {
    
    @Override
    public void formaDePagamento(double valor) {
        System.out.println("Pagando " + valor + " no PIX!");
    }
}
```