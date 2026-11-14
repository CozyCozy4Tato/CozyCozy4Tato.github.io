---
title: "로블록스 스튜디오 UGC: Animation Pack 만들기"
categories: RobloxStudio
# excerpt: ""
---




# 📌 Rig 생성
{: .notice}

<span class="color-keyword">Home 또는 Avatar 탭 → Character</span>

<span class="color-keyword">→ Rig Type = R15</span>

<span class="color-keyword">→ Body Shape = Masculine</span>

<span class="color-keyword">→ Block Avatar (2012)</span>




# 📌 Animation Editor 창 열기
{: .notice}

<span class="color-keyword">Avatar 탭 → Clip Editor</span>

<span class="color-keyword">Explorer 창 → 생성한 Rig 선택</span>




# 📌 Animation Clip 생성
{: .notice}

<span class="color-keyword">Animation Editor</span>

<span class="color-variable">→ Animation Clip 이름 지정</span> : Idle(Idle1, Idle2), Walk, Run, Jump, Fall, Climb, Swim, SwimIdle

<span class="color-variable">→ Animation track에 부위별 Keyframe을 추가해 애니메이션 생성</span>

각 Clip은 10초 이내

<span class="color-variable">→ Looping이 필요한 애니메이션의 경우 Toggle looping animation 활성화</span>

Toggle looping animation → On = Idle, Walk, Run, Fall, Climb, Swim, SwimIdle

Toggle looping animation → Off = Jump

<span class="color-variable">→ ... → Set Animation Priority 지정</span>

Set Animation Priority → Idle = Idle, SwimIdle

Set Animation Priority → Movement = Walk, Run, Jump, Fall, Climb, Swim

<span class="color-variable">→ Go to the Curve Editor</span> : 커브드 애니메이션으로 변경(최종 버전의 경우), 최종 버전이어도 기본으로 퍼블리셔 해두자 백업용

<span class="color-variable">→ ... → Save</span>

<span class="color-variable">→ ... → Publish to Roblox</span>

→ 커브드 애니메이션 최종 버전의 경우

→ Create Animation Object In Workspace = On

→ Animation Type 지정

→ Parent model name 지정(애니메이션 팩으로 만들 클립들을 가질 모델 오브젝트 이름)

<span class="color-keyword">create.roblox.com → Creations → Development items → Animations → Asset ID를 Animation Istance에 사용</span>



Idle의 경우 Weight 값이 높은 Idle일 수록 잦은빈도수(Idle1 : 7, Idle : 3의 배율정도?), 배율로 생각하면 된다.


애니메이션 테스트 내 캐릭터로 바로 하는방법 알아놓자 시간 너무 소요됨



Explorer 에서 파렌트 모델 RMB - Save / Export - Save to Roblox...

Content Type = Avatar Item

Asset Category = Avatar Animations


(사이트에서 검토 후 게시 하는걸 여기에 작성)


# 📌 R15의 관절 구성 XXXX
{: .notice}

<span class="color-control">LowerTorso</span>: 최상위 관절로 아바타 자체의 Position, Rotation을 담당 <br>
├─<span class="color-string">LeftUpperLeg</span> ─ LeftLowerLeg ─ LeftFoot <br>
├─<span class="color-string">RightUpperLeg</span> ─ RightLowerLeg ─ RightFoot <br>
└─<span class="color-string">UpperTorso</span> <br>
　 　├─<span class="color-function">Head</span> <br>
　 　├─<span class="color-function">LeftUpperArm</span> ─ LeftLowerArm ─ LeftHand <br>
　 　└─<span class="color-function">RightUpperArm</span> ─ RightLowerArm ─ RightHand <br>

<span class="color-control">Facial Animation</span>: 얼굴 애니메이션의 경우 모든 부위가 상위 관절이 없음




# 📌 테스트 XXXX
{: .notice}

실행

Workspace의 자신 캐릭터 모델 → Animate의 테스트할 애니메이션의 AnimationContent에 Asset ID 사용

( 더 편한 방법 찾기)




# 📌 Emote 스토어에 등록하기 XXXX
{: .notice}

<span class="color-keyword">Animation Editor</span>

<span class="color-variable">→ Animation Track을 Curve Editor로 전환</span>

<span class="color-variable">→ ... → Set Animation Priority = Action</span>

<span class="color-variable">→ ... → Publish to Roblox → Create Animation Object In Workspace = Emote</span>

<span class="color-keyword">Workspace → Animation 우클릭(Animation Id가 잘 들어갔는지 확인 후) → Save / Export → Save to Roblox... → Content Type = Avatar Item, Asset Category = Emote → 게시</span> (80 로벅스)

<span class="color-keyword">create.roblox.com → Creations → Avatar items → Animations → 게시한 Emote Animation으로 들어가 Configure 탭에서 Publish Item</span> (1500 로벅스)