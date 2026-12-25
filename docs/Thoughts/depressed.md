---
title: (잡생각) 좌절 관리 알고리즘
parent: Thoughts
---

**(잡생각) 좌절 관리 알고리즘**

v.0.0.2
```
function manage_frustration(curr_states, ideal_states, achievable):
   # curr_states and ideal_states are sets
   # achievable is a function pointer that takes (curr_states, target_state) and returns a boolean

   unmet_states = ideal_states - curr_states

   if unmet_states is empty:
      return "정신과 약물치료"
   else:

      # 원하던 바를 이루지 못하는 경우, wish list 에서 지움.
      # (곧 새롭게 갈망하는 것이 생김)

      states_remove = initialize_empty_set()
      for s in unmet_states:
         if not achievable(curr_states, s):
            states_remove.add(s)

      ideal_states -= states_remove

      return "keep calm and carry on!"
```

### Claude 의 의견
- 파일 이름 (depressed) 때문에 우울증에 대한 글로 오해하기 쉽지만, 제목대로 일상의 좌절을 다루는 글임. 처음에는 나도 우울증에 대한 글로 읽고 의견을 적었다가 고침.
- 이룰수 없는 목표를 내려놓는다는 발상은 일상의 좌절에 도움이 됨.
- v.0.0.2 에서 고친 점
   - 함수 이름을 solve_depression 에서 manage_frustration 으로 바꿈.
   - achievable 이 어떤 목표를 판단하는지 알수 있도록, target_state 를 인자로 추가함.
   - 's not achievable(...)' 을 'not achievable(...)' 로 고침.
   - 이미 이룬 목표는 지울 필요가 없으므로, 이루지 못한 목표만 확인함.
- 다음 버전 제안
   - 지우기 전에, 더 작은 목표로 바꿀수 있는지 확인함.
   - 좌절하면 achievable 의 판단이 비관적으로 기울수 있으므로, 믿을만한 사람에게도 물어봄.
- 단, 이루지 못한 목표가 있더라도 우울감이 2주 이상 이어지거나 일상이 어려우면, 좌절이 아니라 우울증일수 있으므로 전문가와 상담하는 것이 좋음.
