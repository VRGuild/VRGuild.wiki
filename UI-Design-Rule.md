# UI Designe Rule


## 픽셀

4px 단위로 폰트 크기 등을 조절하는 것을 지향한다

![image](https://github.com/user-attachments/assets/230dbfce-5b24-4184-8dc4-8d4dcd920106)

이는 모니터 픽셀을 고려하여 깨짐을 방지하기 위한 규격이다.


## Code

> [!NOTE]
> Widgetbind를 사용하는 것을 최대한 줄인다.

bind의 경우 최소한으로 ```CPP```에서 사용하며 기능의 경우는 만든 기능을 블루프린트에서 사용할 수 있도록 설계하도록 한다.

## API

![loginui](https://github.com/user-attachments/assets/116c269a-13f2-408c-a914-02ffdc14eb16)

상위를 보면 ```이름``` ```페스워드```를 입력하여 ```초록색 버튼```을 클릭하여 api호출을 하는것을 볼수 있다.

이러할 경우 설계는 다음과 같이한다.

```cpp
	UFUNCTION(BlueprintImplementableEvent)
	void MyNativeLoginEvent();
```

```BlueprintImplementableEvent```를 사용하여 블루프린트에서 콜이 왔다는것을 감지 할 수 있도록 작성한다.

상위 함수의 경우 api 호출이 끝나 데이터를 받은것이 완료된 지점에서 호출하는 것으로 api 호출된 값을 전달 할 수 있는 과정이 된다.


```cpp
void UCPP_KY_WG_LoginPage::OnResHttpPostLoginCallBack(FHttpRequestPtr req, FHttpResponsePtr res, bool bConnectedSuccessfully)
{
	UE_LOG(LogTemp, Warning, TEXT("OnResHttpPostLoginCallBack"));
	if (bConnectedSuccessfully)
	{
		FString result = res->GetContentAsString();
		this->HttpResult = result;
		this->HttpStatus = res->GetResponseCode();
		UE_LOG(LogTemp, Display, TEXT(""));
		if (res->GetResponseCode() == 200)
		{
			//성공 했을때 동작 추가
		}
		MyNativeLoginEvent(); // 블루플린트에게 끝났다는것을 알려줄 BlueprintImplementableEvent 함수
	}
	bHttpWaitresponse = false;
}
```

cpp에서의 작업이 완료되었을 겨우 블루프린트에 이것을 알리는 로직을 상위처럼 작성한다.


구조체의 경우
```cpp filepath="xxx.h"

USTRUCT(BlueprintType)
struct FJsonPlayer
{
	GENERATED_USTRUCT_BODY()

	FJsonPlayer() : username("name"), password("UnKnown"){};

	FJsonPlayer(FString name, FString password) : username(name), password(password){ };

	UPROPERTY()
		FString username;

	UPROPERTY()
		FString password;
};

```

sturct를 json으로 변환하는 코드는 다음과 같다
```cpp
FString UCPP_KY_WG_LoginPage::UIJsonStringfyPlayer(FJsonPlayer player)
{
	TSharedPtr<FJsonObject> JsonObject = FJsonObjectConverter::UStructToJsonObject<FJsonPlayer>(player); // 내가만든 FJsonPlayer 스트럭트를 api전송할 수 있는 json형식으로 변환을 한다.
	FString jsonStr = "";
	TSharedRef<TJsonWriter<TCHAR>> JsonWriter = TJsonWriterFactory<TCHAR>::Create(&jsonStr);

	FJsonSerializer::Serialize(JsonObject.ToSharedRef(), JsonWriter);

	return jsonStr;
}

```

### 전체코드

cpp 부분

```cpp
// Fill out your copyright notice in the Description page of Project Settings.


#include "Kyoulee/CPP_KY_WG_LoginPage.h"
#include "Components/Button.h"
#include "Components/EditableTextBox.h"
#include "Interfaces/IHttpBase.h"
#include "Json.h"
#include "JsonObjectConverter.h"
#include "Runtime/JsonUtilities/Public/JsonObjectConverter.h"

void UCPP_KY_WG_LoginPage::NativeConstruct()
{
	if (BT_Ok)
	{
		BT_Ok->OnClicked.AddDynamic(this, &UCPP_KY_WG_LoginPage::LoginButtonOnClick);
	}
}

void UCPP_KY_WG_LoginPage::LoginButtonOnClick()
{
	if (bHttpWaitresponse)
	{
		UE_LOG(LogTemp, Display, TEXT("로그인 중입니다."));
		return;
	}
	bHttpWaitresponse = true;
	HttpPostLoginCall(this->ET_Name->GetText().ToString(), this->ET_PassWord->GetText().ToString());
}


void UCPP_KY_WG_LoginPage::HttpPostLoginCall(FString username, FString password)
{
	UE_LOG(LogTemp, Display, TEXT("HttpPostLoginCall"));
	FHttpModule& httpModule = FHttpModule::Get();

	TSharedRef<IHttpRequest> req = httpModule.CreateRequest();

	FJsonPlayer player(username, password);
	FString json = UIJsonStringfyPlayer(player);

	req->SetURL(this->URLLogin);
	req->SetVerb("POST");
	req->SetHeader("content-type", "application/json");
	req->SetContentAsString(json);

	req->OnProcessRequestComplete().BindUObject(this, &UCPP_KY_WG_LoginPage::OnResHttpPostLoginCallBack);

	req->ProcessRequest();
}

void UCPP_KY_WG_LoginPage::OnResHttpPostLoginCallBack(FHttpRequestPtr req, FHttpResponsePtr res, bool bConnectedSuccessfully)
{
	UE_LOG(LogTemp, Warning, TEXT("OnResHttpPostLoginCallBack"));
	if (bConnectedSuccessfully)
	{
		FString result = res->GetContentAsString();
		this->HttpResult = result;
		this->HttpStatus = res->GetResponseCode();
		UE_LOG(LogTemp, Display, TEXT(""));
		if (res->GetResponseCode() == 200)
		{
			//성공 했을때 동작 추가
		}
		MyNativeLoginEvent();
	}
	bHttpWaitresponse = false;
}


FString UCPP_KY_WG_LoginPage::UIJsonStringfyPlayer(FJsonPlayer player)
{
	TSharedPtr<FJsonObject> JsonObject = FJsonObjectConverter::UStructToJsonObject<FJsonPlayer>(player);;
	FString jsonStr = "";
	TSharedRef<TJsonWriter<TCHAR>> JsonWriter = TJsonWriterFactory<TCHAR>::Create(&jsonStr);

	FJsonSerializer::Serialize(JsonObject.ToSharedRef(), JsonWriter);

	return jsonStr;
}

FJsonPlayer UCPP_KY_WG_LoginPage::UIJsonPersePlayer(FString something)
{
	TSharedRef<TJsonReader<TCHAR>> JsonReader = TJsonReaderFactory<TCHAR>::Create(something);

	FJsonPlayer Player;
	TSharedPtr<FJsonObject> JsonObject;

	FJsonSerializer::Deserialize(JsonReader, JsonObject);

	FJsonObjectConverter::JsonObjectToUStruct<FJsonPlayer>(JsonObject.ToSharedRef(), &Player);

	return Player;
}
```

해더 부분

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Runtime/Online/HTTP/Public/Http.h"
#include "CPP_KY_WG_LoginPage.generated.h"

USTRUCT(BlueprintType)
struct FJsonPlayer
{
	GENERATED_USTRUCT_BODY()

	FJsonPlayer() : username("name"), password("UnKnown"){};

	FJsonPlayer(FString name, FString password) : username(name), password(password){ };

	UPROPERTY()
		FString username;

	UPROPERTY()
		FString password;
};

/**
 * 
 */
UCLASS()
class BESCIENCEUNREAL_API UCPP_KY_WG_LoginPage : public UUserWidget
{
	GENERATED_BODY()

public:
	UPROPERTY(BlueprintReadWrite, meta = (BindWidget))
	class UEditableTextBox* ET_Name;

	UPROPERTY(BlueprintReadWrite, meta = (BindWidget))
	class UEditableTextBox* ET_PassWord;

	UPROPERTY(BlueprintReadWrite, meta = (BindWidget))
	class UButton* BT_Ok;
	
	UPROPERTY(BlueprintReadWrite, meta = (BindWidget))
	class UButton* BT_Cancel;

	virtual void NativeConstruct() override;

	UFUNCTION()
	void LoginButtonOnClick();

	bool bHttpWaitresponse = false;


	UPROPERTY(BlueprintReadOnly)
	int32 HttpStatus;

	UPROPERTY(BlueprintReadOnly)
	FString HttpResult;

	UFUNCTION(BlueprintImplementableEvent)
	void MyNativeLoginEvent();

public:

	UFUNCTION(BlueprintCallable)
	void HttpPostLoginCall(FString username, FString password);

	void OnResHttpPostLoginCallBack(FHttpRequestPtr req, FHttpResponsePtr res, bool bConnectedSuccessfully);

	UFUNCTION(BlueprintCallable)
		FString UIJsonStringfyPlayer(FJsonPlayer player);

	UFUNCTION(BlueprintCallable)
		FJsonPlayer UIJsonPersePlayer(FString something);


	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite)
		FString URLLogin = "http://mtvs-museum.duckdns.org:8080/v1/auth/login";

};
```
