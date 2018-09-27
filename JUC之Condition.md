``` java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class JUC {
    /*
    *   Condition使用
    * */
    public static void main(String[] args) {
        final Bussiness bussiness = new Bussiness();
        new Thread(
                new Runnable() {

                    public void run() {

                        for(int i=1;i<=50;i++){
                            bussiness.sub(i);
                        }

                    }
                }
        ).start();

        for(int i=1;i<=50;i++){
            bussiness.main(i);
        }
    }

    static class Bussiness{
        Lock lock =new ReentrantLock();
        Condition condition = lock.newCondition();
        private boolean bShouldSub = true;

        public void sub(int i)
        {
            lock.lock();
            try
            {
                while(!bShouldSub)
                {
                     try{
                         condition.await();
                     }
                     catch(Exception e){
                         e.printStackTrace();
                     }
                }
                for(int j=1;j<=10;j++)
                    System.out.println("sub thread is "+j+";loop is "+i);
                bShouldSub = false;
                condition.signal();
            }
            finally {
                lock.unlock();
            }
        }

        public void main(int i){
            lock.lock();
            try{
                while(bShouldSub)
                {
                    try{
                        condition.await();
                    }
                    catch(Exception e){
                        e.printStackTrace();
                    }
                }
                for(int j=1;j<=100;j++)
                    System.out.println("main thread is "+j+";loop is "+i);
                bShouldSub = true;
                condition.signal();
            }

            finally{
                lock.unlock();
            }
        }

    }

}

```