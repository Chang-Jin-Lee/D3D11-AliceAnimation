## 3D 애니메이션

Dx11을 사용해 3D 애니메이션을 구현해본 프로젝트입니다. 
Assimp, DirectXMath를 주로 사용합니다.

애니메이션과 모션은 Blender를 사용했습니다

https://github.com/Chang-Jin-Lee/D3D11-AliceTutorial 

이 레포의 기반이 되는 애니메이션 기술은 위 프로젝트에서 확인 가능합니다.

### 제공하는 기능
- Animation Blend
- Additive
- Animation Layer
- IK
- Socket

## 실행하기전에 해야할 것들
- vcpkg 경로를 설정
	- Dx11\Directory.Build.Props 파일을 찾아 메모장으로 연다
	- <VcpkgRoot>D:\vcpkg</VcpkgRoot>
	- 위 경로를 내 vcpkg 경로로 변경한다
- IBL Sky박스 다운로드
	- https://drive.google.com/file/d/1OOaj8Zh-6DOiRWh2kgyWCEB9SRHP6ZtJ/view?usp=sharing
	- 위 경로의 IBL Sky 박스를 다운로드한다.
	- 다음의 경로에 다운받고 압축을 푼다. Dx11\Resource\Skybox
