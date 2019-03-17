Welcome to the Data_Structures wiki!


# HASH

M개의 Bucket S개의 Slot
***

Bucket 0 [ Slot0 | Slot | Slot ... | Slot s-1 ]

Bucket 1 [ Slot0 | Slot | Slot ... | Slot s-1 ]

Bucket 2 [ Slot0 | Slot | Slot ... | Slot s-1 ]

Bucket 3 [ Slot0 | Slot | Slot ... | Slot s-1 ]

.
.

Bucket M-1 [ Slot0 | Slot | Slot ... | Slot s-1 ]


hash 부하율:
데이터와 셀 간 이상적인 부하율 = 0.7(원소 7개 / 셀 10개)


*Chaining
- 새로운 항목을 어디에다 새로운 항목을 삽입
  . 키들의 중복을 허용: 연결리스트의 처음에다 삽입
  . 키들의 중복을 허용하지 않음: 연결리스트를 처음부터 탐색해야함으로 연결리스트의 뒤로 가야하고 여기에 삽입하는 것이 자연스러움


***

***
