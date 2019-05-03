\#dev #structure

## #구조

DICT 프로젝트는 다음과 같은 구조를 가지고 있습니다.

```
Service -> Partition -> Tree -> Node
```

- Service : DICT 스키마내에 포함되지 않으며, DICT 프로젝트를 사용하는 서비스 sequence를 의미합니다.
- Partition : 한 서비스내에 DICT 기능을 분리하여 사용하고 싶을 때 사용하는 sequence 입니다.
- Tree : 파티션내에 카테고리 구조를 분류하는 자료형입니다 
- Node : 트리내에 포함되는 데이터입니다.



## #Partition

Partition 은 말 뜻 그대로 한 서비스 내에 분리된 Tree 구조를 구성할 때 사용하는 개념입니다.

JWT를 이용하여 활성화된 Partition 정보를 얻게되며, 데이터의 CRUD 를 처리할 경우 매번 Partition Sequence 를 입력할 필요는 없습니다.



### #Export

Partition 단위로 JSON 데이터를 추출하는 기능을 제공합니다.

Tree 단위로도 추출이 가능하여 세부적인 데이터 추출이 가능합니다.



## #Tree

트리는 3가지 주요 속성을 가지고 있습니다. `Sequence, Code, Path` 입니다.

- Sequence : 유니크키이며, 수정할 수 없습니다. Node Table은 해당 정보를 참조하게 됩니다. 
- Code : 유저에게 노출되는 카테고리정보입니다.
- Path : 노출된 카테고리정보의 순서집합입니다.



### #Path의_집합요소

Path를 구성하는 방법에는 2가지가 있습니다. 

첫번째는 Code 값으로 Path 를표현하는 것과 두번째로는 Sequence 값으로 Path 를 표현하는 것입니다.

두 방법에는 장단점이 있습니다.



`1. Code 값으로 Path 를 구성하는 경우` 

장점은 RESTful API의 이용측면에서 편리합니다. 

Path를 읽을 때 사용자가 입력한 Code 로 구성되어 있기 때문에 

Sequence 와 대조하며 해석하지 않아도 되며 Path 의 의미를 명확히 이해할 수 있습니다.

단점으로는 Code 값에 수정이 있을 경우 해당 Tree 의 Path 뿐 아니라 참조하는 하위 모든 Tree 의 Path를 변경해 줘야 합니다.



`2. Sequence 값으로 Path 를 구성하는 경우` 

장점은 Code 값의 수정시에 Path 값을 바꾸지 않아도 된다는 점입니다.

Path 의 참조는 Sequence 이기 때문에 Code 값의 변경이 있더라도 Path 는 변경이 없습니다.

단점은 Tree 경로의 구성이 직접 입력한 Code 의 값으로 구성된 것이 아니기 때문에 

Sequence 를 Code 값으로 매핑하는 작업이 필요합니다.



>  장단점을 비교해본 결과, 해당 서비스는 RESTful 이용자의 초점에 사용성을 맞추며, 
>
> 쓰기 작업보다는 읽기 작업이 빈번하기 때문에 `Code 값으로 Path 를 구성하는 방법`으로 개발을 진행합니다.



### #Root_Tree

모든 Tree는 Root Tree를 가집니다.

다만 물리적으로 Root 가 존재하지는 않습니다. 

트리에 "a"라는 코드를 최상단에 저장할 시에 `{ code : "a", path : ["a"] }` 값으로 저장할 수 있으며, 

해당 트리는 `"root"(항상존재) -> "a"` 의 경로에 저장되게 됩니다.



다만, Path 를 수정할 때는 문제가 있습니다. 

만약 기존에 존재하는 "a" 경로의 하위 Tree 로 설정하고 싶다면 `{path : ["a"]}` 로 설정한 후에 수정을 요청하면 됩니다.

하지만 "root" 의 하위에 설정하고 싶을 때는 ? 만약 null 을 입력한다면 해당 필드를 수정하지 않겠다는 뜻으로 받아 드리게 됩니다.

따라서 `{path : []}` 의 방법이나 `{path : ["root"]}`의 방법으로 해당 수정요청이 root Tree 로 변경되길 원한다는 것을 나타낼 수 있습니다.

`{path : ["root"]}` 를 사용하면 해당 부분을 인지 하지 못할 경우 에러를 유발할 수 있습니다.  따라서 `{path : []}`의 경우 "root" 임을 약속합니다.



> Path 수정 시 "root" 로 수정을 표현하고 싶을 경우에는 `{ path : [] }` 와 같이 신청할 수 있습니다.



## #Node

Node 는 Tree 에 연결된 아이템 단위입니다. 

Tree 와 Node 는 `1 : n` 의 구조를 가집니다.

Node 는 treeSequence 를 항목으로 가지며 tree 값을 외부키로 참조하고 있어야 합니다. 



### #Node_Type

Node 는 여러가지 타입을 가질 수 있습니다.

- plain text ( 문장 , 경로 )
- partition text ( 분리된 문장 )

등등 다양한 타입의 데이터를 가질 수 있습니다.

