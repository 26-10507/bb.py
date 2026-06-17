# bb.pyimport streamlit as st

st.title("🥗 영양소 분석기")
st.write("음식을 입력하면 대표 영양 정보를 알려줍니다.")

food = st.text_input("음식을 입력하세요 (예: 바나나, 라면, 치킨)").strip()

def show(name, cal, detail, note):
    st.subheader(name)
    st.write(f"🔥 칼로리: {cal}")
    st.write(f"🥗 영양 정보: {detail}")
    st.warning(f"💡 {note}")

if st.button("분석하기"):

    f = food.replace(" ", "").lower()

    # 🍎 과일
    if "바나나" in f:
        show("바나나", "89 kcal", "칼륨, 탄수화물 풍부", "운동 후 에너지 보충")
    elif "사과" in f:
        show("사과", "52 kcal", "식이섬유 풍부", "소화 개선")
    elif "딸기" in f:
        show("딸기", "32 kcal", "비타민C 풍부", "항산화 효과")
    elif "포도" in f:
        show("포도", "69 kcal", "당분, 비타민", "피로 회복")
    elif "수박" in f:
        show("수박", "30 kcal", "수분 많음", "수분 보충")

    # 🥩 단백질/육류
    elif "닭가슴살" in f:
        show("닭가슴살", "120 kcal", "고단백 저지방", "근육 생성")
    elif "소고기" in f:
        show("소고기", "250 kcal", "철분, 단백질", "빈혈 예방")
    elif "돼지고기" in f:
        show("돼지고기", "242 kcal", "비타민B1 풍부", "에너지 생성")
    elif "계란" in f:
        show("계란", "155 kcal", "완전 단백질", "영양 균형")
    elif "연어" in f:
        show("연어", "208 kcal", "오메가3 풍부", "심장 건강")

    # 🥛 유제품
    elif "우유" in f:
        show("우유", "150 kcal", "칼슘, 단백질", "뼈 건강")
    elif "치즈" in f:
        show("치즈", "402 kcal", "칼슘, 지방", "뼈 강화")

    # 🍚 탄수화물
    elif "밥" in f:
        show("흰쌀밥", "200 kcal", "탄수화물 중심", "기본 에너지 공급")
    elif "김밥" in f:
        show("김밥", "320 kcal", "탄수화물 + 단백질", "간편식")
    elif "라면" in f:
        show("라면", "500 kcal", "탄수화물 + 나트륨 높음", "과다 섭취 주의")
    elif "떡볶이" in f:
        show("떡볶이", "480 kcal", "탄수화물 + 당분", "고탄수화물 음식")

    # 🍔 패스트푸드
    elif "치킨" in f:
        show("치킨", "600 kcal", "단백질 + 지방", "고칼로리 음식")
    elif "햄버거" in f:
        show("햄버거", "550 kcal", "탄수화물 + 지방", "패스트푸드")
    elif "피자" in f:
        show("피자", "700 kcal", "탄수화물 + 지방", "고칼로리 음식")
    elif "핫도그" in f:
        show("핫도그", "450 kcal", "탄수화물 + 가공육", "과다 섭취 주의")

    # 🥗 채소
    elif "브로콜리" in f:
        show("브로콜리", "34 kcal", "비타민C, 식이섬유", "항암 효과")
    elif "당근" in f:
        show("당근", "41 kcal", "베타카로틴", "눈 건강")
    elif "시금치" in f:
        show("시금치", "23 kcal", "철분, 비타민", "빈혈 예방")
    elif "양배추" in f:
        show("양배추", "25 kcal", "식이섬유", "소화 도움")

    # 🍫 간식
    elif "초콜릿" in f:
        show("초콜릿", "546 kcal", "당분, 지방", "스트레스 완화")
    elif "과자" in f:
        show("과자", "500 kcal", "탄수화물 + 지방", "고칼로리 간식")
    elif "아이스크림" in f:
        show("아이스크림", "207 kcal", "당분 + 지방", "고당도 음식")

    else:
        if food == "":
            st.warning("음식을 입력하세요!")
        else:
            st.info("데이터에 없는 음식입니다.")
            st.write("👉 일반적인 영양 특성")
            st.write("- 칼로리: 음식에 따라 다름")
            st.write("- 탄수화물 / 단백질 / 지방 포함")
            st.warning("균형 잡힌 식사가 중요합니다")
