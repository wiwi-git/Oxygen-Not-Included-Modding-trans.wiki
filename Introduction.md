이 섹션에서는 모드를 만들기 위한 개발 환경을 다운로드하고 설정하는 방법, 첫 번째 모드를 컴파일하고 게임에서 확인하는 방법을 배우게 됩니다.

이 가이드는 단순한 월드 생성 템플릿이 아닌, 게임 로직을 수정하는 모드 제작에 집중합니다.
월드 생성 관련 내용은 다른 섹션에서 다룹니다.

## Table of Contents

- [전제조건](#prerequisites)
- [모딩 윤리](#modding-ethics)
- [다운로드](#downloads)
- [Visual Studio 설치](#visual-studio-installation)
- [게임 파일 디컴파일](#decompiling-the-game-files)
- [첫번째 모드 만들기](#your-first-mod)

<a name="prerequisites"></a>

## 전제조건

- 최소한의 C# 지식 필요(모드의 난이도에 따라 더 고급 개념도 학습해야 합니다) **우리는 C#을 가르치지 않습니다. 이건 스스로 공부해야 합니다.**
- [Harmony](https://github.com/pardeike/Harmony)에 대한 이해 - 게임 메서드를 패치하기 위해 사용하는 라이브러리입니다. **계속 진행하기 전에 [Harmony documentation](https://harmony.pardeike.net/articles/patching.html)를 읽고 이해하는것이 필수입니다.**
- 개발 환경 구축. Windows, Linux 또는 MacOS(특정 조건 하) 중 하나를 선택할 수 있습니다. **Windows 이외의 플랫폼을 선택하는 경우 도움을 받기 어려울 수 있음.**
  - Windows: 게임에서 사용되는 Visual Studio와 .NET Framework 4.7.1이 필요하며, Visual Studio를 통해 또는 수동으로 설치해야 합니다.
  - Linux/MacOS: `dotnetcore`설치가 필수이며, MSBuild 및 C#을 지원하는 편집기(예: Visual Studio Code)가 필요합니다. 또한 [NuGet](https://www.nuget.org/packages/Microsoft.NETFramework.ReferenceAssemblies.net471/) 에서 제공되는 NET Framework 4.7.1 참조 어셈블리도 필요합니다 .

<a name="modding-ethics"></a>

## 모딩 윤리

가장 먼저, **민폐 끼치지 마세요.**
모딩 커뮤니티는 작고 끈끈합니다. 대부분 서로 알아요.

**지적 재산권을 다루고 있다는 것을 명심하세요.**
게임 코드, 에셋 등 Klei의 파일을 배포할 **권리는 당신에게 없습니다.**
디컴파일된 소스를 저장소에 업로드하는 것은 불법입니다.[Klei의 정책을 반드시 읽어보세요](https://www.klei.com/mod-player-creation-policy).

**모드를 유료로 제공하는 것은 금지입니다.**.  
남의 IP로 돈 벌면 안 됩니다. 기부는 괜찮지만, ‘프리미엄 기능’ 제공 같은 것은 안 됩니다.

**다른 사람과 그들의 작업을 존중하세요. 코드가 공개적으로 사용 가능하다고 해서 복사하여 자신의 것처럼 사용할 수 있는 것은 아닙니다.**  
모든 모더는 자신의 모드 제작에 열심히 노력하며, 자신의 작품이 허가 없이 사용되는 것을 좋아하는 사람은 아무도 없습니다. 많은 사람들이 다른 사람들이 배울 수 있도록 코드를 공개적으로 게시하지만, 자신의 작업물을 노골적으로 복사하면 화를 냅니다. 저장소의 라이선스를 확인하거나 작성자가 저장소 readme 파일에 권한에 대한 내용을 명시했는지 항상 확인하세요. MIT와 같은 라이선스는 코드의 자유로운 사용을 허용하지만, 저장소에 라이선스가 없다면 작성자의 명시적인 허가 없이는 코드를 사용할 수 없다는 것을 의미합니다.

**모르겠으면 물어보세요. 하지만 먼저 스스로 노력하세요.**  
모딩 질문은 [디스코드 모딩 채널](https://discord.gg/oxygennotincluded)에서 도움 받을 수 있습니다.
단, 이 가이드에 이미 있는 내용은 먼저 읽어보고 질문하세요.
~~정말 _멍청한 질문_ 도 있긴 합니다…~~ 하지만 대부분은 간단한 검색을 통해 해결될 수 있습니다.

<a name="downloads"></a>

## 다운로드

아래에서 필수 도구 링크를 확인하실 수 있습니다. 선택 사항으로 표시되지 않은 모든 도구는 필수입니다. 아래 링크된 모든 도구는 무료로 사용하실 수 있습니다.

_무엇을 해야 할지 알고 있다면 다양한 도구를 사용해도 좋지만, 우리가 도울 수 있는 것은 이러한 도구뿐입니다._

<a name="downloads-visual-studio-community-2019"></a>

### Visual Studio Community 2019

**_다운로드링크:_** https://visualstudio.microsoft.com/vs/  
이것은 C#을 편집하고 게임 코드를 탐색하는 기본 도구가 될 것입니다.
_설치 지침은 이 가이드의 다음 장에서 제공됩니다._

Windows가 아닌 플랫폼에서는 다른 대안을 사용해야 하지만, 이 가이드에서는 이에 대해 다루지 않습니다.

<a name="downloads-dotpeek"></a>

### dotPeek

**_다운로드 링크:_** https://www.jetbrains.com/decompiler/download/#section=web-installer  
소스 코드를 읽을 수 있도록 게임 라이브러리를 디컴파일하는 데 사용됩니다.

_대안:_ [dnSpy](https://github.com/0xd4d/dnSpy/releases)

<a name="downloads-notepad"></a>

### Notepad++

**_다운로드 링크:_** https://notepad-plus-plus.org/downloads/  
아니면 다른 괜찮은 텍스트 편집기라도 괜찮습니다. 다만 윈도우 메모장은 쓰지 마세요. 제발요. 싫어할 거예요.

<a name="downloads-assetstudio-optional"></a>

### AssetStudio (선택사항)

**_다운로드 링크:_** https://github.com/Perfare/AssetStudio/releases  
Unity 에셋을 추출하는 간단한 도구입니다. 게임에서 애니메이션 파일을 추출할 수 있습니다. 선택 사항이므로, 사용하지 않는 에셋을 분석하고 싶을 때만 설치하거나, ​​나중에 언제든지 다운로드할 수 있습니다.

<a name="visual-studio-installation"></a>

## Visual Studio 설치

Visual Studio is _huuuuuuuge_, but don't fret - you need only a few things.

In the **Workloads** tab, select _.NET desktop environment_

![image](./img/vsinstall-1.png)

In the **Individual components** tab, select _.NET Framework 4.7.1 SDK_ and _.NET Framework 4.7.1 targeting pack_

![image](./img/vsinstall-2.png)

After it installs, you're good to go.

_Note:_ if you are a student with a _.edu_ email, you may be eligible for a free student license of [Reshaper](https://www.jetbrains.com/resharper/). It's a Visual Studio extension that makes life a bit nicer. Without a student license it's rather expensive, so don't feel pressured to get it.

<a name="decompiling-the-game-files"></a>

## 게임 파일 디컴파일

코드를 수정하려면 먼저 디컴파일해야 합니다. 디컴파일은 컴파일된 게임 어셈블리를 패치의 기반이 되는 읽을 수 있는 코드로 변환하는 과정입니다.

디컴파일에 사용되는 두 가지 유용한 프로그램은 다음과 같습니다.**dotPeek** and **dnSpy**.

<a name="decompiling-the-game-files-locating-the-game-files"></a>

### 게임 파일 찾기

- Steam 라이브러리에서 게임 폴더를 찾으세요 `...\SteamLibrary\steamapps\common\OxygenNotIncluded`
- `\OxygenNotIncluded_Data\Managed` 디렉터리로 이동하세요. 이 폴더에는 모드 제작에 필요한 모든 게임 어셈블리가 들어 있습니다.

<a name="decompiling-the-game-files-decompilation-and-exporting-to-a-project"></a>

### 디컴파일 및 프로젝트로 내보내기

- dotPeek을 열고 `파일 -> 열기`로 이동하여 앞서 언급한 폴더로 이동한 후 `Assembly-CSharp.dll`을 선택합니다.
- 파일이 디컴파일되면 코드를 탐색하고 탐색할 수 있습니다. Visual Studio에서 볼 수 있도록 소스를 프로젝트로 내보내는 것을 **강력히 권장합니다**(다음 단계).
- 왼쪽 사이드바에서 `Assembly-CSharp` 프로젝트를 마우스 오른쪽 버튼으로 클릭한 다음 `프로젝트로 내보내기`를 선택합니다. 다음 옵션을 선택해야 합니다.
- `.sln 파일 만들기`
- 내보내기가 완료된 후 자동으로 열리도록 하려면 `Visual Studio에서 프로젝트 열기`를 선택합니다. 저장한 폴더에서 언제든지 프로젝트를 열 수 있습니다.

<a name="decompiling-the-game-files-navigating-the-code-in-visual-studio"></a>

### Visual Studio에서 코드 탐색하기

디컴파일된 소스가 있으면 코드를 탐색할 준비가 된 것입니다.
_VS를 처음 사용하는 분들을 위해_: Visual Studio는 작업을 더 편리하고 빠르게 수행할 수 있도록 도와주는 다양한 단축키와 단축키를 제공합니다. 예를 들어, 특정 메서드의 사용 사례나 필드의 모든 참조를 찾을 수 있습니다. 시간을 내어 직접 사용해 보고 환경에 익숙해지세요. 온라인에서 VS 단축키 치트 시트를 찾아볼 수도 있습니다.

<a name="your-first-mod"></a>

## Your first mod

<a name="your-first-mod-download-project-template-optional"></a>

### 프로젝트 템플릿 다운로드(선택 사항)

Visual Studio용 간단한 모드 템플릿을 준비했습니다. 이 템플릿을 사용하면 외부 라이브러리 참조와 몇 가지 기본 패치가 포함된 프로젝트를 만들 수 있습니다. [여기](https://github.com/Cairath/Oxygen-Not-Included-Modding/raw/master/resources/ONI%20Mod.zip)에서 다운로드할 수 있습니다.
VS에 추가하려면 다운로드한 .zip 파일(압축을 풀지 마세요!)을 `%USERPROFILE%\Documents\Visual Studio 2019\Templates\ProjectTemplates`에 넣으세요.

<a name="your-first-mod-new-project"></a>

### 새 프로젝트

Visual Studio를 시작합니다. 기본 화면에서 `새 프로젝트 만들기`를 선택한 후, 위 템플릿을 다운로드했는지 여부에 따라 아래 경로 중 하나를 따르세요.

- **프로젝트 템플릿 사용**

템플릿 목록에서 `ONI Mod`를 검색하세요. `솔루션과 프로젝트를 같은 디렉터리에 배치`를 **선택하지 마세요**.
템플릿이 목록에 나타나지 않으면 템플릿을 올바르게 가져왔는지 확인하고 VS를 다시 시작하세요. `다음`을 클릭하여 계속하세요.

- **템플릿 없음**

템플릿 목록에서 `클래스 라이브러리(.NET Framework)`를 선택하세요. `다음`을 클릭한 후 하단 드롭다운에서 **.NET Framework 4.7.1을 선택하세요.**

다음을 클릭한 후 솔루션과 프로젝트의 이름을 선택하세요. 솔루션은 여러 프로젝트의 집합이며, 많은 사람들이 `ONI Mods`와 같은 이름의 솔루션 하나에 여러 프로젝트가 포함되어 있습니다(프로젝트 하나 = 하나의 모드). 모드당 하나의 솔루션을 사용하는 것도 괜찮습니다!

솔루션과 프로젝트의 이름을 지정한 후 `만들기`를 클릭하면 이 단계는 모두 끝납니다.

<a name="your-first-mod-required-game-files"></a>

### 필수 게임 파일

프로젝트를 생성하면 여러 오류가 표시됩니다. 이제 필요한 종속성을 가져올 차례입니다.

- 솔루션을 저장한 폴더로 이동합니다. (`SolutionName.sln` 파일이 있습니다.)
- 해당 디렉터리에 `lib`라는 새 폴더를 만듭니다.
- `...\SteamLibrary\steamapps\common\OxygenNotIncluded\OxygenNotIncluded_Data\Managed` 폴더로 돌아가서 다음 파일을 찾아 `lib` 디렉터리에 복사합니다.
- `Assembly-CSharp.dll`
- `Assembly-CSharp-firstpass.dll`
- `0Harmony.dll`
- `UnityEngine.dll`
- `UnityEngine.CoreModule.dll`
- 아래에는 이 모드에서는 필요하지 않지만 언젠가는 사용하게 될 가능성이 높은 다른 자주 사용되는 파일들이 나열되어 있습니다.
- `UnityEngine.UI.dll`
- `Unity.TextMeshPro.dll`
- `UnityEngine.ImageConversionModule.dll`

모든 파일을 추가했으면 프로젝트를 빌드해 보세요(사이드바에서 프로젝트 이름을 마우스 오른쪽 버튼으로 클릭하고 `빌드`를 클릭하세요). 이제 모든 파일을 인식하고 문제없이 빌드될 것입니다.
참조를 찾을 수 없는 문제가 발생하는 경우 Visual Studio를 다시 시작하거나 참조를 수동으로 다시 추가하세요.

<a name="your-first-mod-game-log"></a>

### 게임 로그

게임 출력 로그는 `%USERPROFILE%\AppData\LocalLow\Klei\Oxygen Not Included\player.log`에 있습니다. 이 파일은 여러분의 든든한 친구가 될 것입니다. 쉽게 접근할 수 있는 곳에 바로가기를 생성하세요. Notepad++로 여세요. 로그 사용 방법에 대한 자세한 내용은 다른 페이지에 게시될 예정입니다.

<a name="your-first-mod-first-look-at-the-code"></a>

### 코드 첫 번째 살펴보기

이제 Harmony 패치에 대해 잘 알고 계실 겁니다. 아직 모르시겠다면 설명서를 다시 읽어보세요. 모딩에서 가장 중요한 작업 중 하나는 원래 게임 로직을 수정하는 패치를 작성하는 것입니다. 몇 가지 방법이 있는데, 여기서는 가장 기본적인 방법을 살펴보겠습니다.

`Db_Initialize_Patch`는 패치 클래스의 예시입니다(예제 프로젝트의 파일, [여기에서 다운로드 가능](https://github.com/Cairath/Oxygen-Not-Included-Modding/blob/master/examples/ONI%20Hello%20World%20Mod/ONIMod/Patches.cs)).

```cs

# Patches.cs

using HarmonyLib;

namespace ONIMod
{
	public class Patches
	{
		[HarmonyPatch(typeof(Db))]
		[HarmonyPatch("Initialize")]
		public class Db_Initialize_Patch
		{
			public static void Prefix()
			{
				Debug.Log("I execute before Db.Initialize!");
			}

			public static void Postfix()
			{
				Debug.Log("I execute after Db.Initialize!");
			}
		}
	}
}
```

`Db_Initialize_Patch`에는 원본 코드에서 `Db.Initialize()` 전후에 실행되는 두 개의 패치가 포함되어 있습니다(Harmony 문서를 읽을 마지막 기회!). 앞서 언급한 게임 로그 파일에서 `Debug.Log()`의 결과를 확인할 수 있습니다.

모든 패치는 어딘가에 저장되어야 합니다. 일반적으로 패치가 있는 더 큰 클래스(이 경우 `Patches` 클래스)이거나, 논리적으로 나누어야 할 필요가 있는 경우 몇 개의 작은 클래스가 저장될 수도 있습니다. 패치 클래스를 어디에 두는지는 중요하지 않지만 깔끔하게 유지하는 것이 좋습니다. 나중에 코드를 다시 확인해야 하므로 나중에 후회할 만한 작업은 하지 마세요.

결과 파일 `Patches.cs`에는 예제 모드에서 사용할 모든 패치가 포함된 `Patches` 클래스가 있습니다. 패치를 등록하거나 실행하기 위해 별도의 작업을 수행할 필요가 없습니다. 기본적으로 게임이 자동으로 패치를 가져와서 시작할 때 적용합니다. 패치 프로세스를 더 많이 제어하고 싶거나 패치 전이나 후에 뭔가 해야 할 일이 있다면, [UserMod2](Mod-Structure#usermod2)를 읽기 목록에 추가하세요.

<a name="your-first-mod-mod-yaml-and-mod_info-yaml"></a>

### mod.yaml 와 mod_info.yaml

모드는 두 개의 메타데이터 파일을 사용합니다. 자세한 내용은 다음 장에서 설명합니다.

다음 파일을 만들어야 합니다.

`mod.yaml` - 이 파일 없이도 모드가 작동하지만, 절대 생략하지 마세요!

```yaml
title: "Your Mod Title"
description: "Something About Your Mod"
staticID: "yourSuperCoolMod"
```

`mod_info.yaml` - 이 파일은 절대적으로 필요하며 이 파일이 없으면 모드가 작동하지 않습니다.

```yaml
supportedContent: ALL # 가능한 옵션: ALL, EXPANSION1_ID, VANILLA_ID
minimumSupportedBuild: 468097 # 모드를 로드할 가장 낮은 게임 버전
version: 1.0.0 # 모드 목록에 표시되는 모드 버전. 본인 및 사용자 정보용
APIVersion: 2 # 모드가 Harmony 2를 사용하고 있으며 mergedown 변경 사항을 위해 업그레이드되었음을 명시하는 데 필요합니다.
```

이러한 파일, 해당 속성 및 모드 구조에 대한 자세한 내용은 [모드 구조](Mod-Structure)을 참조하세요.

<a name="your-first-mod-testing-the-mod"></a>

### 모드 테스트

모드를 컴파일한 후(`릴리스` 버전으로 컴파일해야 합니다!) 게임 모드 디렉터리로 옮겨야 합니다.

**모드의 dll만** 옮기고, 참조되는 게임 파일은 옮기지 마세요. 위에서 언급한 `mod_info.yaml`과 `mod.yaml`도 포함하세요.

`%USERPROFILE%\Documents\Klei\OxygenNotIncluded\mods`에는 세 개의 폴더가 있습니다(폴더가 없다면 새로 만들어 주세요).

- `\Dev` - 개발 중인 모드가 위치해야 하는 폴더입니다. 이 폴더의 모드가 충돌하더라도 게임을 다시 시작할 때 자동으로 비활성화되지 않습니다. 테스트용으로 사용하세요.
- `\Steam` - Steam에서 구독하는 모드가 자동으로 다운로드됩니다. 모드 충돌 시(모든 모드) 모드가 자동으로 비활성화됩니다.
- `\Local` - 로컬에 설치된 모드. 그렇지 않으면 `\Steam`처럼 작동합니다.

다른 플랫폼에서는 다음 디렉터리를 찾을 수 있습니다.

- Linux: `~/.config/unity3d/Klei/OxygenNotIncluded/mods`
- Mac: `~/Library/Application Support/unity.Klei.Oxygen Not Included/mods` _(잘못된 결정을 내렸으니, 앞으로 많은 것을 알아내야 할 겁니다)_

각 모드는 별도의 폴더가 있어야 합니다. 예를 들어 `ExampleMod` 경로는 다음과 같습니다.
`...\Klei\OxygenNotIncluded\mods\Dev\ExampleMod\`

- `ExampleMod.dll`
- `mod.yaml`
- `mod_info.yaml`

파일이 올바른 위치에 있는지 확인한 후 게임을 실행하고 `MODS` 버튼을 클릭하세요. 목록에서 모드를 찾아 활성화한 후 게임을 다시 시작하세요.

모드가 제대로 작동했는지 확인하려면 게임 로그를 열고 모드가 출력한 두 줄을 확인하세요. `I execute before Db.Initialize!`와 `I execute after Db.Initialize!`입니다.

두 줄을 찾았다면 축하합니다. 첫 번째 모드는 성공적으로 실행되었습니다.
