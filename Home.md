# 学习aidl

 aidl是android接口描述语言，类似protobuf.通过aidl命令可以将后缀为aidl的接口声明文件换成java文件。主要用于实现RPC(remote procedure communication).但是它的实现没有RMI(remote method invoke)来的直接了当。

1. aidl命令比较难使用，可以直接使用AS,创建aidl文件，会在gen目录下生成对应java文件，个人理解android把aidl文件当作资源文件处理，只不过编译后生成的是java源文件。
2. 生成的对应的java文件中最重要的是Stub（存根）类，可以理解为你定义接口的实现。最重要的接口asInterface和asBinder返回给系统用于通信。
```
/**
 * Cast an IBinder object into an your declared interface,
 * generating a proxy if needed.
 */
```

### aidl操作步骤

1. 创建aidl文件，申请你要用于通信的接口。通信的核心思想就是cs框架。如果你想实现客户端调用服务器方法，需要服务实现相关的接口，当然如果想让服务器通知客户端，也就是服务器调用客户端的方法，可以注册Callback,这个时候需要新定义一个aidl，用于让客户端实现相应的接口。
```
package com.azmohan.testaidl;
import com.azmohan.testaidl.TestCallback;
// Declare any non-default types here with import statements

interface IMyAidlInterface {
    /**
     * Demonstrates some basic types that you can use as parameters
     * and return values in AIDL.
     */
    void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
            double aDouble, String aString);

    void registerCallback(TestCallback callback);

    void unregisterCallback(TestCallback callback);

}

```

```
package com.azmohan.testaidl;

// Declare any non-default types here with import statements
import android.graphics.Rect;
import com.azmohan.testaidl.Rectangle;
interface TestCallback {
    void notifyDataChanged(in Rect rect);
    void notifyCustomDataChanged(inout Rectangle rect);
}
```

2. 实现相应的接口。

需要new对应接口的Stub，然后实现你需要实现的接口，这个很好理解，Stub出了要实现你定义的接口，还有一个重要的作用是向系统返回一个Binder用于通信。

```
      public static com.azmohan.testaidl.IMyAidlInterface asInterface(android.os.IBinder obj) {
            if ((obj == null)) {
                return null;
            }
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (((iin != null) && (iin instanceof com.azmohan.testaidl.IMyAidlInterface))) {
                return ((com.azmohan.testaidl.IMyAidlInterface) iin);
            }
            return new com.azmohan.testaidl.IMyAidlInterface.Stub.Proxy(obj);
        }

        @Override
        public android.os.IBinder asBinder() {
            return this;
        }
```

3. 把你的接口暴露给客户端

android是能service的onBind接口，把Binder传递给客户端的，Binder其实就是Stub，也就是你接口实现的对象。

```
private IMyAidlInterface.Stub mBinder = new IMyAidlInterface.Stub() {
        @Override
        public void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, String aString) throws RemoteException {
            Log.i("azmohan", "anInt:" + anInt + ",aLong:" +
                    aLong + ",aBoolean:" + aBoolean + ",aFloat:" + aFloat + ",aDouble:" + aDouble + ",aString:" + aString);

            if (mCallbackList.size() > 0) {
                for (TestCallback callback : mCallbackList) {
                    if (callback != null) {
                        android.graphics.Rect rect = new android.graphics.Rect(1, 2, 3, 4);
                        Log.i("azmohan", "notifyDataChanged");
                        callback.notifyDataChanged(rect);
                        Rectangle rectangle = new Rectangle(5, 6, 7, 8);
                        callback.notifyCustomDataChanged(rectangle);
                    }
                }
            }
        }

        @Override
        public void registerCallback(TestCallback callback) throws RemoteException {
            Log.i("azmohan", "registerCallback callback:" + callback + ",isContains:" + mCallbackList.contains(callback));
            if (callback != null && !mCallbackList.contains(callback)) {
                Log.i("azmohan", "registerCallback");
                mCallbackList.add(callback);
            }
        }

        @Override
        public void unregisterCallback(TestCallback callback) throws RemoteException {
            if (callback != null && mCallbackList.contains(callback)) {
                mCallbackList.remove(callback);
            }
        }
    };

    @Override
    public IBinder onBind(Intent intent) {
        Log.i("azmohan", "RemoteService onBind");
        return mBinder;
    }
```

 4. 客户端访问Stub对象，需要实现ServiceConnection的onServiceConnected和onServiceDisconnected接口，然后bindService.把ServiceConnection对象和远程服务绑定。onServiceConnected会返回一个IBinder,其实就是Stub对象，只不过你需要类型转换(cast)而已。
得到Stub对象，你就可以调用它的方法了(执行对象的行为),就像本地调用一样，并且这个方法是同步的。
```
      fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent = new Intent("com.azmohan.remoteserver");
                intent.setPackage("com.azmohan.testaidl");
                Log.i("azmohan", "bindService");
                bindService(intent, mConnection, Context.BIND_AUTO_CREATE);
            }
        });
```

```
     private ServiceConnection mConnection = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName componentName, IBinder iBinder) {
            Log.i("azmohan", "onServiceConnected");
            mRemoteServer = IMyAidlInterface.Stub.asInterface(iBinder);
            Log.i("azmohan", "onServiceConnected mRemoteServer:" + mRemoteServer);
            try {
                mRemoteServer.registerCallback(mCallback);
                mRemoteServer.basicTypes(1, 2, true, 3.0f, 4.0d, "azmohan");
            } catch (RemoteException e) {
                Log.i("azmohan", "RemoteException e:" + e.toString());
                e.printStackTrace();
            }
        }

        @Override
        public void onServiceDisconnected(ComponentName componentName) {
            try {
                mRemoteServer.unregisterCallback(mCallback);
            } catch (RemoteException e) {
                e.printStackTrace();
            }
            mRemoteServer = null;
        }
    };
```

6. 如果服务器要调用客户端的接口，客户也要实现Stub,并且先把需要调用的接口注册给服务器。

```
    private TestCallback mCallback = new TestCallback.Stub() {
        @Override
        public void notifyDataChanged(Rect rect) throws RemoteException {
            Log.i("azmohan", "rect:" + rect.toShortString());
        }

        @Override
        public void notifyCustomDataChanged(Rectangle rect) throws RemoteException {
            Log.i("azmohan", "rectangle : " + rect.toString());
        }
    };
```

### 注意

跨进程传递数据，需要服务器和客户端能对数据达成共识，都能理解。这也是aidl支持数据类型，出了java的基本数据类型(primitive data types:int long float double String ...),就是实现android parcelable接口的数据类型。例如Bitmap,Rect等，只要实现parcelable的数据就可以用于跨进程传递，android系统负责Object的mashalling和unmashalling.当然可以自定义aidl支持的数据类型，只需要实现parcelable接口即可。

### parcelable接口实现

1. 需要实现parcelable接口writeToParcel接口。
2. 定义静态的creater字段，实现Parcelable.Creator。
3. 创建aidl文件，用于申明自定义数据类型的引用。

```
// Rectangle.aidl.aidl
package com.azmohan.testaidl;

// Declare any non-default types here with import statements
parcelable Rectangle;

```

```
package com.azmohan.testaidl;

import android.os.Parcel;
import android.os.Parcelable;

/**
 * Created by azmohan on 17-8-14.
 */

public final class Rectangle implements Parcelable {
    public int left;
    public int top;
    public int right;
    public int bottom;

    public Rectangle() {

    }

    public Rectangle(int left, int top, int right, int bottom) {
        this.left = left;
        this.top = top;
        this.right = right;
        this.bottom = bottom;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder(32);
        sb.append("Rectangle : ").append("left = ").append(left)
                .append(" , ").append("top = ").append(top).append(" , ")
                .append("right = ").append(right).append(" , ").append("bottom = ").append(bottom);
        return sb.toString();
    }

    public Rectangle(Parcel parcel) {
        readFromParcel(parcel);
    }

    public void readFromParcel(Parcel parcel) {
        left = parcel.readInt();
        top = parcel.readInt();
        right = parcel.readInt();
        bottom = parcel.readInt();
    }

    public void writeToParcel(Parcel out) {
        out.writeInt(left);
        out.writeInt(top);
        out.writeInt(right);
        out.writeInt(bottom);
    }

    public static final Parcelable.Creator<Rectangle> CREATOR = new Parcelable.Creator<Rectangle>() {
        @Override
        public Rectangle createFromParcel(Parcel parcel) {
            return new Rectangle(parcel);
        }

        @Override
        public Rectangle[] newArray(int size) {
            return new Rectangle[size];
        }
    };

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel parcel, int i) {
        writeToParcel(parcel);
    }
}

```

### 遗留问题

android ipc binder通讯。








