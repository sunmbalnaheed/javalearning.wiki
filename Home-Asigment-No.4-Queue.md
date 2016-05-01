
package queuecls;

public class Queue{

int front, rear, queueSize , e ;

int queArr[] = new int[queueSize];

public Queue(int size) {

       this.front = -1;

       this.rear = -1;

       this.queueSize = size;

       this.queArr = new  int[queueSize];


}

void enQueue(int e){

    if(front == -1)

        front = 0;

    else if(rear == (queueSize-1) )

            System.out.println("overflow occur:");

    else

         rear = rear +1;

         queArr[rear] = e;
}

int deQueue() {

    e = 0;

    if((front == -1) || (front > rear))

        System.out.println("underflow occur:");

    else

        e = queArr[front];

        front = front +1;

        return e;

}

void display(){

    System.out.println("queue elements are:");

    for(int i = front; i<=rear; i++)

        System.out.println("queArr[i]");

}

}

public class queuecls {

 public static void main(String[] args) {

    Queue obj = new Queue(10);

    obj.enQueue(23);

    obj.enQueue(32);

    obj.enQueue(45);

    obj.deQueue();

    obj.display();
    
    
}

}