# Introdução
Olá, essa é a **Wiki Extra** do nossso **_Hands ON - Parcial_**.

Nesta página, detalharemos o que não foi possível explorar em nossa [Apresentação Parcial - Ciclo III](https://docs.google.com/presentation/d/1LpZ0B2lwbN0kdhc17g2D-zs2XVspng71RH8F6HTquHk/edit?usp=sharing):

- Planejamento de Atividades
- Detalhes de implementação

As seções a seguir apresentam em detalhes os tópicos listados.

# Planejamento de Atividades

Dividimos a equipe em três principais frentes: 
- **System UI (Notification e Service)**;
- **MediaPipe**;
- **Portabilidade**

 A figura a seguir ilustra o cronograma de atividades do nosso Hands ON.

![Captura de tela 2025-02-12 202536](https://github.com/user-attachments/assets/7fb85a37-182c-4a79-b9fd-d02ae50962c4)


**O cronograma completo pode ser visualizado em [link](https://docs.google.com/spreadsheets/d/1fPZ-9Rk96AR7kP-gLfQbWNmCcrvZkYbHAL0Eeu_Ldq4/edit?usp=sharing)**.

# Codificação
## Implementação do Serviço

Para a implementação do Service, precisávamos criar todos os códigos para o fluxo correto. Para tanto realizamos primeiro a criação da interface AIDL. No seguinte path : aosp/frameworks/base/core/java/android/os/devtitans/IWaspService.aidl

```java

package android.os.devtitans;

/**
    * @hide
    */

interface IWaspService {
    // Método para modificar o texto da notificação
    String modifyNotificationText(String appName, String originalText);
    
    // Método para obter o texto modificado
    String getModifiedText(String appName);
    
    // Método para verificar se existe texto modificado para um pacote
    boolean hasModifiedText(String appName);
    
    // Método para limpar o cache de textos modificados
    void clearModifiedTexts();
}
```

Posteriormente realizamos a implementação dos métodos na classe WaspService, no path aosp/frameworks/base/services/core/java/com/android/server/notification/devtitans/WaspService.java. Aqui a lógica é usar o método modifynotification dentro da classe NotificationManagerService para alterar as notificações e salvar na cache, o get é pra ser usado na SystemUi para realizar o set do texto modificado na hora que a notificação é colapsada.

```java

package com.android.server.notification.devtitans;

import android.os.devtitans.IWaspService;
import android.util.Log;
import java.util.HashMap;
import java.util.Map;


public class WaspService extends IWaspService.Stub {
    private static final String TAG = "WaspService:";
    private Map<String, String> modifiedTexts;

    public WaspService() {
        modifiedTexts = new HashMap<>();
        Log.d(TAG, "WaspService iniciado");
    }

    @Override
    public String modifyNotificationText(String appName, String originalText) {
        String modifiedText = "DevTitans: " + originalText;
        modifiedTexts.put(appName, modifiedText);
        return modifiedText;
    }
    
    @Override
    public String getModifiedText(String appName) {
        return modifiedTexts.get(appName);
    }
    
    @Override
    public boolean hasModifiedText(String appName) {
        return modifiedTexts.containsKey(appName);
    }
    
    @Override
    public void clearModifiedTexts() {
        modifiedTexts.clear();
    }

}
```
A classe gerenciadora coordena a comunicação entre clientes e a implementação do serviço, e é responsável por:

* Gerenciar o ciclo de vida do serviço
* Controlar a inicialização
* Atua como intermediária entre clientes e implementação

Nossa implementação está feita em aosp/frameworks/base/core/java/android/app/devtitans/WaspManager.java

```java
package android.app.devtitans;

import android.content.Context;
import android.os.devtitans.IWaspService;
import android.os.RemoteException;
import android.os.ServiceManager;
import android.util.Log;
import android.annotation.Nullable;
import android.annotation.NonNull;

public class WaspManager {
    private static final String TAG = "WaspManager";

    public static final String SERVICE_NAME = Context.WASP_SERVICE;

    private final Context mContext;
    private final IWaspService mService;
    
    /** @hide */
    public WaspManager(@NonNull Context context, @NonNull IWaspService service) {
        mContext = context;
        mService = service;
    }
    
    @Nullable
    public String modifyNotificationText(@NonNull String appName, @NonNull String originalText) {
        try {
            return mService.modifyNotificationText(appName, originalText);
        } catch (RemoteException e) {
            Log.e(TAG, "Failed to modify notification text", e);
            return originalText;
        }
    }
    @Nullable
    public String getModifiedText(@NonNull String appName) {
        try {
            return mService.getModifiedText(appName);
        } catch (RemoteException e) {
            Log.e(TAG, "Failed to get modified text", e);
            return null;
        }
    }

    public boolean hasModifiedText(@NonNull String appName) {
        try {
            return mService.hasModifiedText(appName);
        } catch (RemoteException e) {
            Log.e(TAG, "Failed to check modified text", e);
            return false;
        }
    }
    
    public void clearModifiedTexts() {
        try {
            mService.clearModifiedTexts();
        } catch (RemoteException e) {
            Log.e(TAG, "Failed to clear modified texts", e);
        }
    }

    /** 
     * Pegando a interface WaspService do system service manager
     * @hide
    */
    public static IWaspService getService() {
        return IWaspService.Stub.asInterface(ServiceManager.getService(SERVICE_NAME));
    }
}
```
E através do SystemServer chegamos ao ponto de entrada para inicialização e lançamentos dos serviços 

```java
        t.traceBegin("StartWaspService");
         try {
             WaspService service = new WaspService();
             ServiceManager.addService(Context.WASP_SERVICE, service);
             if (ServiceManager.getService(Context.WASP_SERVICE) == null) {
                 throw new RuntimeException("WaspService registration failed");
             }
             Slog.i(TAG, "WaspService started successfully");
         } catch(Throwable e) {
             Slog.e(TAG, "Failed starting WaspService", e);
         }
         t.traceEnd()
```
Além disso também precisamos registrar o serviço no SystemServiceRegistry:

```java
         registerService(Context.WASP_SERVICE, WaspManager.class,
             new CachedServiceFetcher<WaspManager>(){
                 @Override
                 public WaspManager createService(ContextImpl ctx) throws ServiceNotFoundException {
                     Log.d(TAG, "Wasp Service in service registry");
                     IBinder binder = ServiceManager.getService(Context.WASP_SERVICE);
                     IWaspService service = IWaspService.Stub.asInterface(binder);
                     Log.d(TAG, "calling manager constructor service");
                     return new WaspManager(ctx,service);
                 }
             });
```
Por fim modificamos os arquivos de política de segurança, os quais garantem o controle de acsso, para isso modificamos o service_contexts e o service.te, adicionando o nosso servicó



## Integração do Notification Manager

Após realizarmos a criação do serviço Dummy, necessitávamos usá-lo quando a notificação é criada, e para isso modificamos a classe aosp/frameworks/base/services/core/java/com/android/server/notification/NotificationManagerService.java. 

```java
/*Método auxiliar para o usar o serviço, o qual vai apenas realizar a alteração do Texto e depois salvar na cache */
         private void modifyNotificationWithWaspService(StatusBarNotification n, Notification notification, boolean isCallNotificationAndCorrectStyle) {
 
             Context context = NotificationManagerService.this.getContext();
             if(mWaspManager == null){
                 mWaspManager = context.getSystemService(WaspManager.class);
             }
             
             try{
                 Bundle extras = notification.extras;
                 String appName = n.getPackageName();
                 
                 if(extras.containsKey(Notification.EXTRA_TEXT)){
                     String originalText = extras.getString(Notification.EXTRA_TEXT);
                     String modifiedText = mWaspManager.modifyNotificationText(appName, originalText);
 
                 }
                 extras.putBoolean("modified_by_wasp", true);
             } catch(Exception e){
                 Slog.e(TAG, "Erro ao modificar notificação com WaspService: " + e.getMessage());
             }
 
         }

```
E então chamamos dentro do método postNotification(). A implementação está mais detalhada está [aqui](https://github.com/wasp-lahis/DevTITANS-Hands-On-AOSP/tree/feat/service/aosp)


# Adição de Novo Tile: **LLMNotification**

Para estender as funcionalidades do sistema, foi adicionado um novo Tile chamado LLMNotification dentro da classe DevelopmentTiles. Esse Tile permite alternar um estado específico no sistema utilizando as propriedades do Android (SystemProperties). Abaixo, detalhamos a implementação e sua configuração no manifest.

# Implementação do Tile
A implementação do Tile foi realizada na classe LLMNotification, que herda de DevelopmentTiles. Esse Tile permite alternar um estado de notificação específico através de um Quick Settings Tile, utilizando a propriedade LLM_NOTIFICACAO para armazenar o estado.

`public static class LLMNotification extends DevelopmentTiles {`
    `private static final int SETTING_VALUE_ON = 1;`
    `private static final int SETTING_VALUE_OFF = 0;`
    `private Context mContext;`
    `@Override`
    `public void onCreate() {`
        `Log.d(LLM_NOTIFICACAO, "Ölaaaa");`
        `super.onCreate();`
        `mContext = getApplicationContext();`
    `}`

    `@Override`
    `protected boolean isEnabled() {`
        `final String value = SystemProperties.get(LLM_NOTIFICACAO);`
        `return value.equals("1");`
    `}`

    @Override
    protected void setIsEnabled(boolean isEnabled) {
        SystemProperties.set(LLM_NOTIFICACAO, isEnabled ? "1" : "0");
    }
}

# Explicação do Código

**onCreate():** Método chamado na inicialização do Tile. Ele registra um log para depuração e obtém o contexto da aplicação.
**isEnabled():** Verifica o estado atual da propriedade LLM_NOTIFICACAO. Retorna true se o valor for "1", indicando que o Tile está ativo.
**setIsEnabled(boolean isEnabled):** Define o estado do Tile. Se isEnabled for true, define a propriedade como "1", ativando o Tile; caso contrário, define como "0", desativando-o.

Essa abordagem utiliza SystemProperties, permitindo a alternância de estados de maneira eficiente e rápida, sem a necessidade de armazenar dados em SharedPreferences ou banco de dados.

# Registro no Manifest
Para que o novo Tile seja reconhecido pelo sistema como um Quick Settings Tile, ele foi registrado no arquivo AndroidManifest.xml com as permissões e configurações adequadas.

<service
    android:name=".development.qstile.DevelopmentTiles$LLMNotification"
    android:label="LLM Resumo"
    android:icon="@drawable/tile_icon_show_taps"
    android:permission="android.permission.BIND_QUICK_SETTINGS_TILE"
    android:exported="true"
    android:enabled="false">
    <intent-filter>
        <action android:name="android.service.quicksettings.action.QS_TILE" />
    </intent-filter>
    <meta-data 
        android:name="android.service.quicksettings.TOGGLEABLE_TILE"
        android:value="true"/>
</service>


# Explicação do Manifest

* **android:name:** Especifica a classe que implementa o Tile (LLMNotification).
* **android:label:** Define o nome exibido no Quick Settings como "LLM Resumo".
* **android:icon:** Define o ícone do Tile utilizando um recurso de drawable (tile_icon_show_taps).
* **android:permission:** Requer a permissão BIND_QUICK_SETTINGS_TILE para permitir que o Tile seja adicionado no Quick Settings.
* **android:exported:** Define como true para que o Tile possa ser acessado pelo sistema.
* **android:enabled:** Inicialmente definido como false, o Tile só será ativado quando necessário.
* **intent-filter:** Especifica a ação QS_TILE, indicando que esse serviço é um Quick Settings Tile.
* **meta-data:** Define que o Tile é "toggleable", permitindo alternar seu estado diretamente no Quick Settings.

# Resumo

Esse novo **Tile(LLMNotification)**  foi adicionado para oferecer um controle rápido e fácil de um estado específico do sistema utilizando SystemProperties. Com essa abordagem, o estado é armazenado de maneira eficiente e acessível através do Quick Settings Tile, proporcionando uma experiência de usuário prática e responsiva.

Essa implementação pode ser estendida para outros Tiles no futuro, seguindo a mesma estrutura e utilizando DevelopmentTiles como base.


