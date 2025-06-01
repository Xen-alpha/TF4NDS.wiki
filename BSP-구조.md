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
ChatGPT는 이렇게 해설한다.
```text
0 | Entities | 텍스트 기반 엔티티 정의 (플레이어 위치, 라이트 등)
-- | -- | --
1 | Planes | 평면 정보 (분할 기준)
2 | Vertices | 3D 정점 정보 (float[3])
3 | Nodes | BSP 트리 내부 노드
4 | Texture Info | 텍스처 정렬, 스케일, 이름 등
5 | Faces | 폴리곤 면 정보
6 | Lightmaps | 조명 정보
7 | Clipnodes | 충돌 감지를 위한 노드
8 | Leafs | BSP 리프 노드 (공간 분할의 최종 결과)
9 | Marksurfaces | 리프가 참조하는 Face 인덱스들
10 | Edges | 면을 구성하는 간선 정보
11 | Surfedges | Face가 참조하는 Edge 인덱스들
12 | Models | BSP 서브모델들 (맵 전체 또는 움직이는 오브젝트)
```