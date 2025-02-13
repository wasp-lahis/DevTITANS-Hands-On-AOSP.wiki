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

Posteriormente realizamos a implementação dos métodos na classe WaspService, no path 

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

## Implementação do Notification Manager


