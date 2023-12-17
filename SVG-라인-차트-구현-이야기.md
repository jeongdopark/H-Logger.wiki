# SVG 라인 차트 구현 이야기

![LineChart](https://github.com/jeongdopark/H-Logger/assets/72500346/c182b712-e136-4300-afa3-8e78bc2a0bd4)

## SVG 차트 구현 계기

기록된 몸무게와 미션 수행률에 대한 시각화를 위해 각각 라인 차트와 도넛 차트가 필요했습니다.<br/>

- 프로젝트와 어울리는 라인 차트
- 자유로운 커스텀

위 두 가지의 고민을 하며 라이브러리 차트를 서치했습니다.<br/>
하지만, 라이브러리를 사용하는 것보다 라인 차트와 도넛 차트를 SVG로 구현을 통해 위 두 가지 문제를 해결하는 동시에 차트 라이브러리의 용량을 줄일 수 있습니다. <br/>
위와 같은 생각의 흐름을 통해 SVG로 라인 차트와 도넛 차트를 구현하게 되었습니다.<br/>

## 구현 과정 
<img width="380" alt="스크린샷 2023-12-18 오전 1 10 42" src="https://github.com/jeongdopark/H-Logger/assets/72500346/f1086678-b62f-45bd-aa16-e569119f78ce">

위와 같은 UI를 구현하고자합니다. <br/>

<img width="421" alt="스크린샷 2023-12-18 오전 1 11 26" src="https://github.com/jeongdopark/H-Logger/assets/72500346/f8bdb171-4e49-4165-8a09-0ab246b9d69b">

## X축 위치 잡기
몸무게 데이터는 날짜와 몸무게 프로퍼티를 갖는 객체 형태로 있습니다. <br/>
X축에는 date, Y축에는 weight를 기준으로 차트를 구현합니다.<br/>
정확히는 X축은 일정한 간격으로 위치하고 있으므로 date 값을 기준이 아닌,<br/>
**x : 최초 x position + [ 데이터 개수 / 전체 X축 길이 ] * index 입니다.**

<img width="479" alt="스크린샷 2023-12-18 오전 1 12 37" src="https://github.com/jeongdopark/H-Logger/assets/72500346/b2920e62-8141-440d-ade4-f6b2a2245219">

즉, 각 데이터의 X축 위치는 상수의 값인 초기 x위치만 설정하면 됩니다. <br/>

## Y축의 위치
Y축의 범위는 광범위 한 범위 0 ~ 100이 아닌, 유저의 데이터 최솟값과 최댓값 내에서 시각화해야합니다.

<img width="428" alt="스크린샷 2023-12-18 오전 1 15 01" src="https://github.com/jeongdopark/H-Logger/assets/72500346/2eb9e30d-3ed1-4b53-baf7-3c43155c04a3"> 

<br/>
유저의 데이터를 Container 내부에서 세로 중앙에 분포하기 위해서는 데이터의 평균이 Container의 중간에 위치해야합니다.

위 그림을 예시로 데이터의 평균이 79는 Container 높이의 중간인 100px에 위치해야합니다.<br/>
그렇다면, 각 데이터의 Y위치는  <br/>
y : Container 높이 중간값 + (Container 높이 중간값 - weight *  Container 높이 중간값 / 데이터 평균값 ) * scale <br/>
[ 상수 scale을 곱해주어 눈에 띄는 변화량을 설정합니다 ] <br/>
<br/>

### 각 데이터 좌표 계산
```js
for (let i = 0; i < sort_weight.length; i++) {
        point_arr.push({
          x: WEIGHT_LINE_CONST.START_X_POS + X_INTERVAL * i,
          y: SVG_VIEWBOX.AVERAGE_HEIGHT + (SVG_VIEWBOX.AVERAGE_HEIGHT - sort_weight[i].weight * (SVG_VIEWBOX.AVERAGE_HEIGHT / average)) * SVG_VIEWBOX.SCALE,
        });
      }
```


### 좌표에 라인 그리기
1. <S.ChartContainer/> 컨테이너에 position:relative 설정하여 틀을 잡았습니다.
2. <S.ChartLi x={point.x}> 각 데이터의 X 좌표를 나타냅니다.
3. <S.GraphCircle/> svg circle 좌표에 원을 그립니다.
4. <S.Polyline/> svg polyline 각 좌표를 선으로 이어줍니다.


```js
const LineGraph = ({ points, sortUserWeight }: lineGraphProps): JSX.Element => {
  const POLYLINE_POINT = points.map((e) => `${e.x + 45}, ${e.y + 29}`).join(" ");
  return (
    <S.ChartContainer>
      <ul>
        {points.map((point, index) => {
          const dotDate = dotDateFormat(String(sortUserWeight[index].date));

          return (
            <S.ChartLi x={point.x}>
              <svg viewBox="0 0 20px 20px" width={50} height={205} style={{ zIndex: "999" }}>
                <S.GraphLineWrapper>
                  <S.GraphCircle
                    cx="5"
                    cy={point.y}
                    r="2.5"
                    stroke={THEME.BACKGROUND_COLOR.GREEN}
                    fill={THEME.BACKGROUND_COLOR.GREEN}
                    strokeWidth="5"
                  />
                </S.GraphLineWrapper>
              </svg>
              <S.ChartText>{dotDate}</S.ChartText>
            </S.ChartLi>
          );
        })}
      </ul>
      <S.SVGContainer>
        <svg viewBox={`0 0 ${maxPointX} 100px`} width={maxPointX} height="100%">
          <S.Polyline
            points={POLYLINE_POINT}
            fill="none"
            stroke={THEME.BACKGROUND_COLOR.GREEN_4}
            strokeWidth="6"
          />
        </svg>
      </S.SVGContainer>
    </S.ChartContainer>
  );
};
```