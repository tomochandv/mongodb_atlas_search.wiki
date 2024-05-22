cluster를 생성 하였으면 search index를 만들어 줘야 합니다.

자 어떻게 해야 할까요?

일단 검색을 어떻게 하는게 좋을지는 여러분의 비지니스 로직에 맞게 collection을 생성 하셨을테니 이를 이용하여 index를 해보도록 하죠.

일단 저는 collection의 형태가 아래와 같습니다.

```json
{
  "_id": {
    "$oid": "6646f8c8b2e35d00d8a40c02"
  },
  "brandName": "Sigma-Aldrich",
  "brandId": {
    "$oid": "6646f8c7b2e35d00d8a40c01"
  },
  "catalogType": "0",
  "categoryId": {
    "$oid": "6646f8c7b2e35d00d8a40c00"
  },
  "categoryName": "Reagent",
  "productCode": "401765",
  "name": "Benzene",
  "subName": "anhydrous, 99.8%",
  "createdAt": {
    "$date": "2024-05-17T06:27:20.185Z"
  },
  "info": {
    "solubility": null,
    "purity": "99.8%",
    "assays": null,
    "density": null,
    "boilingPoint": null,
    "meltingPoint": null,
    "flashPoint": null,
    "molecularWeight": null,
    "molecularFormula": null,
    "storageTemperature": null,
    "shippingTemperature": null,
    "mdlNo": null,
    "version": null,
    "category": null,
    "casno": "71-43-2",
    "expireDatetime": null
  },
  "msds": [
    {
      "url": "https://www.sigmaaldrich.com/KR/ko/sds/sial/401765",
      "createdAt": {
        "$date": "2024-05-03T06:00:04.000Z"
      }
    }
  ],
  "products": [
    {
      "productCode": "401765-100ML",
      "optionValue": "100ML",
      "unit": "ml",
      "volume": 100
    },
    {
      "productCode": "401765-10L",
      "optionValue": "10L",
      "unit": "l",
      "volume": 10
    },
    {
      "productCode": "401765-12X100ML",
      "optionValue": "12X100ML",
      "unit": "ml",
      "volume": 100
    },
    {
      "productCode": "401765-1L",
      "optionValue": "1L",
      "unit": "l",
      "volume": 1
    },
    {
      "productCode": "401765-250ML",
      "optionValue": "250ML",
      "unit": "ml",
      "volume": 250
    },
    {
      "productCode": "401765-2L",
      "optionValue": "2L",
      "unit": "l",
      "volume": 2
    }
  ],
  "search": "Sigma-Aldrich Benzene anhydrous, 99.8% 401765 71-43-2 71432  401765-100ML   401765-10L   401765-12X100ML   401765-1L   401765-250ML   401765-2L "
}
```

위 json을 보시면 제품명, 브랜드명, 브랜드가있는 collection의 id 등등 이 있습니다.

여기서 저는 search 라는 것을 만들어 사용자가 검색할때 필요한 부분을 모두 넣었습니다. 

물론 스페이스 한개를 넣어서요.

이렇게 하는 이유는

index를 해당 키에 설정을 하고, 스페이스를 기준으로 단어를 나누어 검색이 되게 하기 위함입니다.

자 이제 오른쪽의 Atlas Search 항목을 눌러 줍니다.
<img width="227" alt="스크린샷 2024-05-22 오전 10 18 33" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/b40098dd-a258-401b-acd4-37e5e15d472f">

그 다음 이용할려는 cluster를 선택후 버튼을 눌러줍니다.

<img width="889" alt="스크린샷 2024-05-22 오전 10 21 04" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/a8bd821f-d2e0-4f4e-a371-ad50b9e2f55d">


저 같은 경우에는 기존에 만든 인덱스가 있어 항목이 나오지만 여러분은 아무 항목도 없을거에요.

<img width="1696" alt="스크린샷 2024-05-22 오전 10 22 35" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/71d47f93-a7b0-4536-b9cc-3a6fb11f41d8">


Create Search Index 버튼을 눌러줍니다.


VIsual Editor를 선택후 Next.

<img width="1696" alt="스크린샷 2024-05-22 오전 10 22 35" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/711dde85-46a5-403f-91d6-f41f7f1f6e2a">


인덱스 명을 입력하시고, search를  할려는 database와 collection을 선택한후, next 버튼을 눌러줍니다.

<img width="1105" alt="스크린샷 2024-05-22 오전 10 24 46" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/320d95a1-5425-4911-998f-775b8df402ff">


## 이제 설정 부분입니다.

만약 이대로 Create Search Index 버튼을 누른다면

모든 키에대해 dynamic으로 인덱스가 걸립니다.

그러나 좋은 성능을 바라신다면 다이나믹으로 모든 키에 거는건 바람직하지 못합니다.

그러므로 Refine Your Index를 눌러줍니다.

### ES의 어떠한 형태로 분석하게 할건지 선택합니다.

특별한 기능을 원하지 않으시면 인텍스 분석은 lucene.standard 가 가장 무난 합니다.

기능별로 궁금하시면 여기를 보세요.
[https://www.mongodb.com/docs/atlas/atlas-search/analyzers/](https://www.mongodb.com/docs/atlas/atlas-search/analyzers/)


### Field Mappings

Choose a use case template for text search 항목은 Full Text Search 일거고, 

Field Name은 search 라는 키가 되겠네요.

<img width="941" alt="스크린샷 2024-05-22 오전 10 35 34" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/6425a93e-e7fe-453b-9566-abc31b35b85a">


이제 제일 밑에 save changes 를 눌러줍니다.

끝입니다. 간단하죠.

테스트를 하기 위하여

방금전에 만든 인덱스를 클릭하여 들어간후 Search Tester를 눌러줍니다.

검색어를 넣고 search를 하면 짜잔 데이터가 나옵니다.


<img width="1271" alt="스크린샷 2024-05-22 오전 10 38 45" src="https://github.com/tomochandv/mongodb_atlas_search/assets/1677218/3118162d-216c-446e-81bb-bb1b7e8a8ec5">


이렇게 매우 간단하게 구성 할 수 있습니다.

운영 걱정은 하지 않아도 됩니다. 이를 이용하여 좀더 빠른 검색을 구성 할 수 있겠네요.

다음번에는 동의어 검색 기능에 대해 알려 드리 도록 하겠습니다.
