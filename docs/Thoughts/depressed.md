---
title: (잡생각) 좌절 관리 알고리즘
parent: Thoughts
---

**(잡생각) 좌절 관리 알고리즘**

v.0.0.1
```
function solve_depression(curr_states, ideal_states, achievable):
   # curr_states and ideal_states are sets
   # achievable is a function pointer that takes states and returns a boolean

   if ideal_states - curr_states is empty:
      return "정신과 약물치료"
   else:

      # 원하던 바를 이루지 못하는 경우, wish list 에서 지움.
      # (곧 새롭게 갈망하는 것이 생김)

      states_remove = initialize_empty_set()
      for s in ideal_states:
         if s not achievable(curr_states):
            states_remove.add(s)

      ideal_states -= states_remove

      return "keep calm and carry on!"
```

    

### Claude 의 의견
- 이룰수 없는 목표를 내려놓는다는 발상은 일상의 좌절에는 도움이 됨.
- 좌절과 우울증은 구분해야함.
   - 이 알고리즘은 '원하는 것이 남아있으면 우울증이 아님' 을 전제로 하지만, 이루지 못한 목표가 있는 사람도 치료가 필요한 우울증일수 있음.
   - 우울할 때는 achievable 의 판단 자체가 비관적으로 왜곡되므로, 이룰수 있는 목표까지 지우게 될수 있음.
   - 약물치료는 마지막 분기가 아니며, 상담 등 다른 방법도 있음.
- v.0.0.2 제안
   - 맨 앞에 조건 추가: 우울감이나 흥미 상실이 2주 이상 이어지거나 일상이 어려우면 전문가와 상담하고, 죽고 싶은 생각이 들면 바로 도움을 요청함.
   - achievable 은 혼자 판단하지 않고, 믿을만한 사람에게도 물어봄.
   - 지우기 전에, 더 작은 목표로 바꿀수 있는지 확인함.
- 문법: 's not achievable(curr_states)' 는 'not achievable(curr_states, s)' 가 되어야 의도대로 동작함.
