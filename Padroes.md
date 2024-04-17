# Padrões usados
* Factory
* Decorator
* Observer
* fachada
* strategy

## Factory
Usado para fazer as instancias de cada tipo de hambúrguer pedido;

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
Para avisar quando o lanche fica pronto

## fachada
Sera usada de interface 

## Strategy
Para selecionar o método de pagamento