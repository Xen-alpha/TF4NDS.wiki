## 구조
BSP 파일은 헤더와 Lump라고 불리는 엔티티 별 구역으로 구성된다.
### 헤더
* 'IBSP' 헤더 문자열이 맨 앞에 존재한다.
* 그 다음 15개의 lump 정보 구조체가 있다. 구조는 다음과 같다.
```c
struct lump_t {
  int offset;
  int length;
}
```
### Lump
엔티티, 맵 평면, 텍스처, 모델링 노드, 광원 등을 저장하는 구역들인데 구체적으로 어떤 역할을 하는지 추가 바람.

다음은 Lump ID 정의다(C언어)
```c
#define   LUMP_ENTITIES   	0
#define   LUMP_PLANES      	1
#define   LUMP_TEXTURES   	2
#define   LUMP_VERTEXES   	3
#define   LUMP_VISIBILITY   	4
#define   LUMP_NODES      	5
#define   LUMP_TEXINFO   	6
#define   LUMP_FACES      	7
#define   LUMP_LIGHTING   	8
#define   LUMP_CLIPNODES   	9
#define   LUMP_LEAFS      	10
#define   LUMP_MARKSURFACES 	11
#define   LUMP_EDGES      	12
#define   LUMP_SURFEDGES   	13
#define   LUMP_MODELS      	14
```