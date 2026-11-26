# 컴퓨팅기반문제해결 20분반 과제4
# 92612794 홍주하
#
# 바닥재 견적 계산기
# 방의 가로, 세로 길이를 입력하면 필요한 바닥재 박스 수와 총 견적 금액을 계산해 준다.

# 기본 설정값
BOX_AREA = 2.2            # 바닥재 1박스가 덮는 면적 (m²)
BOX_PRICE = 45000         # 1박스 가격 (원)
LOSS_RATE = 0.1           # 자르고 버려지는 양을 생각해서 10% 더 사기
LABOR_PER_M2 = 15000      # 시공비 (m²당 원)


# 입력한 가로, 세로가 0보다 큰지 확인하는 함수
def is_valid_size(width, height):
    return width > 0 and height > 0


# 가로 x 세로로 방 면적(m²)을 구하는 함수
def calc_area(width, height):
    return width * height


# m²를 평수로 바꿔주는 함수 (1평 = 약 3.3058 m²)
def to_pyeong(area):
    return area / 3.3058


# 필요한 바닥재 박스 수를 구하는 함수
# 손실률만큼 더 계산하고, 소수점이 남으면 올림해서 박스는 항상 정수로 나오게 했다
def calc_boxes(area, box_area=BOX_AREA, loss_rate=LOSS_RATE):
    need = area * (1 + loss_rate) / box_area
    need = round(need, 6)           # 20 * 1.1 같은 계산에서 생기는 아주 작은 오차 제거
    boxes = int(need)
    if need > boxes:                # 소수점이 남아있으면 1박스 더 필요
        boxes = boxes + 1
    return boxes


# 박스 수 x 박스 가격 = 자재비
def calc_material_cost(boxes, box_price=BOX_PRICE):
    return boxes * box_price


# 자재비가 50만 원 이상이면 5% 할인해 주는 함수
def get_discount(material_cost):
    if material_cost >= 500000:
        return int(material_cost * 0.05)
    return 0


# 시공을 맡기면 면적 x 시공비 단가, 아니면 0원
def calc_labor_cost(area, with_labor):
    if with_labor:
        return int(area * LABOR_PER_M2)
    return 0


# 공급가액 = 자재비 - 할인 + 시공비
def calc_supply(material_cost, discount, labor_cost):
    return material_cost - discount + labor_cost


# 부가세 10%
def calc_vat(supply):
    return int(supply * 0.1)


# 계산된 결과를 견적서처럼 출력하는 함수
def print_estimate(area, pyeong, boxes, material_cost, discount, labor_cost, supply, vat):
    print("-" * 36)
    print("             바닥재 견적서")
    print("-" * 36)
    print(f"방 면적      : {area:.1f} m² ({pyeong:.1f}평)")
    print(f"필요 박스 수 : {boxes} 박스")
    print(f"자재비       : {material_cost:,} 원")
    print(f"할인         : -{discount:,} 원")
    print(f"시공비       : {labor_cost:,} 원")
    print(f"공급가액     : {supply:,} 원")
    print(f"부가세(10%)  : {vat:,} 원")
    print("-" * 36)
    print(f"총 견적 금액 : {supply + vat:,} 원")
    print("-" * 36)


# 전체 흐름을 담당하는 함수: 입력 -> 계산 -> 출력
def main():
    print("=== 바닥재 견적 계산기 ===")
    width = float(input("방 가로 길이(m): "))
    height = float(input("방 세로 길이(m): "))

    # 잘못된 값이면 계산하지 않고 바로 끝낸다
    if not is_valid_size(width, height):
        print("길이는 0보다 커야 합니다. 다시 실행해 주세요.")
        return

    answer = input("시공도 맡기시겠습니까? (y/n): ")
    with_labor = (answer == "y")

    # 위에서 만든 함수들을 순서대로 호출
    area = calc_area(width, height)
    pyeong = to_pyeong(area)
    boxes = calc_boxes(area)
    material_cost = calc_material_cost(boxes)
    discount = get_discount(material_cost)
    labor_cost = calc_labor_cost(area, with_labor)
    supply = calc_supply(material_cost, discount, labor_cost)
    vat = calc_vat(supply)
    print_estimate(area, pyeong, boxes, material_cost, discount, labor_cost, supply, vat)


main()
