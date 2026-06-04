<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>방어기제 10가지</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --bg:#0f0f13;
    --surface:#1a1a22;
    --surface2:#22222e;
    --border:#2e2e3e;
    --text:#f0eff6;
    --text2:#9897aa;
    --text3:#5e5d70;
  }
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'Noto Sans KR',sans-serif;
    font-size:15px;
    line-height:1.6;
    padding-bottom:48px;
  }
  header{
    padding:28px 20px 18px;
    border-bottom:1px solid var(--border);
    margin-bottom:8px;
  }
  .count-badge{
    display:inline-block;
    background:#1e1a3a;
    color:#9f97e8;
    font-size:11px;
    font-weight:700;
    padding:3px 11px;
    border-radius:20px;
    margin-bottom:10px;
    letter-spacing:.05em;
  }
  header h1{font-size:21px;font-weight:700;letter-spacing:-.02em;margin-bottom:4px}
  header p{font-size:13px;color:var(--text2)}
  .list{padding:8px 14px}
  .card{
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:16px;
    margin-bottom:10px;
    overflow:hidden;
  }
  .card.open{border-color:var(--accent)}
  .card-header{
    display:flex;align-items:center;gap:12px;
    padding:14px 16px;cursor:pointer;
    user-select:none;-webkit-tap-highlight-color:transparent;
  }
  .emoji-wrap{
    width:42px;height:42px;border-radius:12px;
    display:flex;align-items:center;justify-content:center;
    font-size:21px;flex-shrink:0;
  }
  .title-wrap{flex:1;min-width:0}
  .num{font-size:10px;color:var(--text3);font-weight:700;letter-spacing:.1em;margin-bottom:1px}
  .title{font-size:15px;font-weight:700;color:var(--text);line-height:1.3}
  .subtitle{font-size:12px;color:var(--text2);margin-top:2px;font-style:italic;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .chevron{font-size:18px;color:var(--text3);transition:transform .25s;flex-shrink:0;line-height:1}
  .card.open .chevron{transform:rotate(180deg)}
  .card-body{
    display:none;
    padding:0 16px 16px;
    border-top:1px solid var(--border);
    padding-top:14px;
    animation:fadeIn .2s ease;
  }
  .card.open .card-body{display:block}
  @keyframes fadeIn{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:translateY(0)}}
  .label{
    font-size:10px;font-weight:700;letter-spacing:.1em;
    color:var(--text3);text-transform:uppercase;
    margin-top:14px;margin-bottom:5px;
  }
  .label:first-child{margin-top:0}
  .body-text{font-size:13px;color:var(--text2);line-height:1.75}
  .tag{
    display:inline-block;font-size:11px;font-weight:500;
    padding:3px 11px;border-radius:20px;margin-top:2px;
  }
  .example-box{
    background:var(--surface2);
    border-radius:10px;
    padding:11px 14px;
    font-size:13px;
    color:var(--text);
    line-height:1.75;
    margin-top:4px;
    border-left:3px solid var(--accent);
    border-radius:0 10px 10px 0;
  }
  .example-box .ex-label{
    font-size:10px;font-weight:700;letter-spacing:.08em;
    color:var(--accent);opacity:.85;
    text-transform:uppercase;margin-bottom:6px;
  }
</style>
</head>
<body>
<header>
  <div class="count-badge">심리 상담 레퍼런스</div>
  <h1>방어기제 10가지</h1>
  <p>개념 · 일상 패턴 · 실전 발화</p>
</header>
<div class="list" id="list"></div>
<script>
const cards=[
  {num:"01",icon:"🌫️",accent:"#6c8ccc",ebg:"#0e1525",title:"억압 (Repression)",sub:"무의식적인 망각",target:"억압된 기억 보유자",core:"가장 기초적인 방어기제. 수치스럽거나 고통스러운 기억을 자신도 모르게 무의식 속으로 강제로 눌러버리는 현상. 일부러 잊으려는 게 아니라 저절로 기억에서 지워짐.",pattern:"끔찍한 사고나 학대를 당한 사람이 \"그 시절 기억만 필름이 끊긴 것처럼 전혀 안 나요\"라고 말함. 기억은 없지만 원인 모를 불안이나 신체 증상으로 나타남.",quote:'"분명히 내 인생을 바꾼 큰 사건이었고 부모님이 이혼하셨던 해인데, 신기하게 중학교 2학년 시절 기억만 통째로 지워진 것 같아요. 아무리 떠올리려고 해도 하얀 도화지처럼 아무것도 생각이 안 나요."',tagBg:"#0e1525",tagColor:"#6c8ccc"},
  {num:"02",icon:"🎧",accent:"#5cb8a0",ebg:"#091e1a",title:"억제 (Suppression)",sub:"의식적인 주의 전환",target:"비교적 성숙한 방어 패턴",core:"고통스러운 감정을 '의식적으로' 통제하고 미뤄두는 것. '억압'과 달리 자각이 있음. \"지금은 나중에 생각하자\"며 스스로 주의를 다른 곳으로 돌리는 비교적 성숙한 방어벽.",pattern:"큰 실연 후 중요한 면접이 있을 때, \"지금 울어봐야 소용없어. 일단 면접 끝내고 마음껏 슬퍼하자\"라며 생각을 억지로 끊어냄.",quote:'"그 생각을 하면 자꾸 눈물이 나고 손이 떨려요. 그래서 일부러 유튜브에서 제일 시끄러운 예능을 틀어놓거나, 귀가 찢어질 정도로 음악을 크게 들으면서 그 생각을 머릿속에서 억지로 밀어내고 있어요."',tagBg:"#091e1a",tagColor:"#5cb8a0"},
  {num:"03",icon:"🪞",accent:"#D85A30",ebg:"#201008",title:"투사 (Projection)",sub:"내 허물을 남에게 뒤집어씌우기",target:"피해의식·피해망상 패턴",core:"자기 내부의 용납할 수 없는 충동이나 적개심을 타인의 것인 양 책임을 전가하는 기제. 내가 상대를 미워하는데 \"저 사람이 나를 미워한다\"고 믿어버림.",pattern:"본인이 동료들을 질투하면서, 오히려 \"우리 팀 사람들이 나를 시기해서 따돌리려 한다\"며 피해자 코스프레를 하거나 강한 피해망상을 보임.",quote:'"저는 가만히 있는데 왜 사람들이 저를 보면 못 잡아먹어서 안달인지 모르겠어요. 다들 저를 질투하고 어떻게든 꼬투리 잡아서 깎아내리려고 눈에 불을 켜고 감시하는 게 눈에 다 보여요."',tagBg:"#201008",tagColor:"#D85A30"},
  {num:"04",icon:"🍋",accent:"#BA7517",ebg:"#1e1505",title:"합리화 (Rationalization)",sub:"신 포도와 이룰 수 없는 과제",target:"좌절·실패 경험자",core:"좌절이나 실패에 그럴싸한 이성적 이유를 대며 자존감을 보호하는 기제. 이솝우화 '신 포도(저 포도는 어차피 시어서 안 먹어)'가 대표적.",pattern:"원하는 직장 시험에서 떨어졌을 때 \"어차피 거긴 야근만 많고 비전도 없었어. 안 가길 잘했지\"라며 상황을 왜곡해 정신승리함.",quote:'"이번에 프로젝트에서 제외된 거요? 전혀 아쉽지 않아요. 어차피 팀장이 자기 라인 챙기려고 짠 판이었고, 제가 들어가 봐야 독박처럼 고생만 했을 텐데 오히려 잘된 일이죠. 똥 밟을 뻔했다가 피한 셈이에요."',tagBg:"#1e1505",tagColor:"#BA7517"},
  {num:"05",icon:"🔬",accent:"#378ADD",ebg:"#0a1522",title:"주지화 (Intellectualization)",sub:"감정을 지식으로 은폐하기",target:"5번 유형 (탐구자) · 머리 중심",core:"고통스러운 감정을 직접 마주하기 두려워 상황을 추상적·지적인 분석 언어로만 다루는 현상. 대화에서 감정은 철저히 거세되고 논리와 지식만 남음.",pattern:"시한부 선고를 받은 환자나 가족이 슬퍼하는 대신 병의 발병 기전, 생존율 통계, 최신 논문 데이터만 하루 종일 검색하며 의학 전문가처럼 냉정하게 토론함.",quote:'"어머니가 돌아가셨을 때 눈물이 나진 않았어요. 인간의 노화와 죽음은 생물학적으로 자연스러운 엔트로피 증가 법칙에 따른 현상일 뿐이니까요. 슬퍼하기보다는 장례 절차의 행정적 효율성에 집중했습니다."',tagBg:"#0a1522",tagColor:"#378ADD"},
  {num:"06",icon:"🏋️",accent:"#639922",ebg:"#111a05",title:"승화 (Sublimation)",sub:"본능적 충동의 사회적 예술화",target:"공격성·결핍 에너지 보유자",core:"사회적으로 용납되기 어려운 공격성이나 깊은 결핍·고통을 예술·운동·종교적 헌신 등 가치 있는 활동으로 전환하는 기제. 가장 성숙한 방어기제로 분류됨.",pattern:"내면에 폭력적인 공격성이 가득한 사람이 격투기 선수가 되어 에너지를 합법적으로 분출하거나, 실연의 고통을 애절한 발라드로 작곡해 대중의 사랑을 받음.",quote:'"집안에 있으면 답답하고 화가 치밀어 올라서 미칠 것 같았어요. 그래서 무작정 헬스장에 가서 토할 때까지 바벨을 들었습니다. 그렇게 몸을 혹사시키고 땀을 흠뻑 흘리고 나면 신기하게 마음이 차분해지더라고요."',tagBg:"#111a05",tagColor:"#639922"},
  {num:"07",icon:"🫧",accent:"#9F6AD4",ebg:"#170f28",title:"퇴행 (Regression)",sub:"유아기로의 후퇴",target:"4번 유형 (예술가) · 주관력 부족한 청년",core:"감당하기 힘든 스트레스를 마주했을 때 성숙한 발달 단계를 포기하고 과거의 유아기·어린 시절 행동 방식으로 돌아가 버리는 기제.",pattern:"동생이 태어나자 잘 가리던 대소변을 못 가리는 아이, 혹은 직장에서 질책받은 성인이 이불 뒤집어쓴 채 엉엉 우는 모습.",quote:'"어려운 과제가 쏟아지거나 부모님이 싸우시면 저도 모르게 침대에 누워 아기처럼 몸을 웅크리게 돼요. 아무것도 생각하기 싫고, 그냥 누가 저를 통째로 안아서 대신 다 해결해 줬으면 좋겠다는 생각만 들어요."',tagBg:"#170f28",tagColor:"#9F6AD4"},
  {num:"08",icon:"😇",accent:"#D4537E",ebg:"#22091a",title:"반동형성 (Reaction Formation)",sub:"속마음과 정반대로 행동하기",target:"1번 유형 (개혁가) · 가슴 중심",core:"무의식 속 수용하기 힘든 욕구나 감정(증오·시기)이 유발하는 불안을 막기 위해 겉으로는 완전히 정반대의 과장된 행동을 보이는 기제. \"미운 놈 떡 하나 더 준다\"",pattern:"속으로는 동료가 꼴 보기 싫은데, 오히려 그 동료에게 과도하게 밝은 미소를 지으며 커피를 사주고 칭찬을 남발하는 과잉 친절로 나타남.",quote:'"그 친구가 저를 배신했을 때요? 아뇨, 전혀 화나지 않았어요. 오히려 그 친구가 오죽 힘들었으면 그랬을까 싶어 마음이 아프더라고요. 진심으로 그 친구가 잘되기를 기도해 주고 있고, 만나면 더 따뜻하게 안아줄 거예요."',tagBg:"#22091a",tagColor:"#D4537E"},
  {num:"09",icon:"💢",accent:"#1D9E75",ebg:"#061a12",title:"전치 (Displacement)",sub:"종로에서 뺨 맞고 한강에서 화풀이",target:"억압된 분노 보유자",core:"진짜 위협 대상에게는 감정을 표현하지 못하고, 전혀 무관하지만 만만하고 안전한 대리 대상에게 감정을 쏟아내는 기제.",pattern:"상사에게 혼난 아버지가 집에 와서 자녀에게 불같이 화를 내고, 그 자녀는 반려견을 발로 차는 연쇄적인 화풀이 구도.",quote:'"낮에 진상 고객 때문에 스트레스를 너무 받았어요. 퇴근하고 집에 왔는데 남편이 한마디 하길래, 순간 이성이 끊겨서 냄비를 집어던지고 소리를 질렀어요. 남편한테 낼 화가 아니었는데..."',tagBg:"#061a12",tagColor:"#1D9E75"},
  {num:"10",icon:"📺",accent:"#7F77DD",ebg:"#100e22",title:"격리 (Isolation)",sub:"기억과 감정의 강제 이혼",target:"트라우마 경험자 전반",core:"고통스러운 과거 기억은 그대로 떠올리면서도, 그 사건과 얽힌 고통스러운 감정만 의식에서 철저히 분리해 마비시키는 기제. 주변은 '멘탈이 강하다'고 착각하기 쉬움.",pattern:"교통사고 현장을 목격하거나 큰 범죄 피해를 입은 사람이 CCTV 화면 설명하듯 아주 덤덤하고 무감각하게 진술하는 상태.",quote:'"어릴 때 아버지가 어머니를 때리고 집안 살림을 다 부쉈던 적이 많아요. 피가 흐르고 구급차가 오고 그랬죠. 근데 그냥 그런 일이 있었다는 사실만 기억나지, 슬프다거나 무섭다는 느낌은 전혀 없어요. 그냥 남의 집 이야기 같아요."',tagBg:"#100e22",tagColor:"#7F77DD"},
];

const list=document.getElementById("list");
cards.forEach(d=>{
  const el=document.createElement("div");
  el.className="card";
  el.style.setProperty("--accent",d.accent);
  el.innerHTML=`
    <div class="card-header">
      <div class="emoji-wrap" style="background:${d.tagBg}">${d.icon}</div>
      <div class="title-wrap">
        <div class="num">${d.num}</div>
        <div class="title">${d.title}</div>
        <div class="subtitle">${d.sub}</div>
      </div>
      <div class="chevron">⌄</div>
    </div>
    <div class="card-body">
      <div class="label">개념 및 특징</div>
      <div class="body-text">${d.core}</div>
      <div class="label">주요 대상</div>
      <span class="tag" style="background:${d.tagBg};color:${d.tagColor}">${d.target}</span>
      <div class="label" style="margin-top:14px">일상 표출 패턴</div>
      <div class="body-text">${d.pattern}</div>
      <div class="label">실전 발화 예시</div>
      <div class="example-box">
        <div class="ex-label">✦ 실제 사례</div>
        ${d.quote}
      </div>
    </div>
  `;
  el.querySelector(".card-header").addEventListener("click",()=>el.classList.toggle("open"));
  list.appendChild(el);
});
</script>
</body>
</html>
