# 목적 : 
- 기존 HPDF flow 보다 더 진보된 flow 로써, 각 step 마다 flexILM model을 통해서 top에 update 진행할 수 있으며, ILM model과는 달리 top에서 block interface logic에 대해서는 modify가 가능하다는 점에서 유용함. 
# 단점 : 
- eGR 이든 Detail routing 이든 routing 에 대한 INFO가 RC grid 로 되어있는데, ILM은 block 내부 interface logic과 routing이 되지 않지만 FlexILM은 routing이 진행이 되기 때문에 시간 소요가 좀 더 있을 것으로 예상됨.

# FLOW 
1. chip design에서 partitioning 필요.
- 
2. 


<!-- 
update_module_model -cell <block_name> 을 지정하면, top에서 해당 block에 대해서 session을 innovus로 열어 ECO 및 나머지 작업이 가능하다.
주로 ECO할 때 임의로 유용할 것으로 보이며, 확인 용으로도 가능할 것으로 보인다.
block에 대해 update를 하고 나면, create_module_model -type {pnr lef flexilm} 으로 하여 3type을 저장하는 것이 좋다.
이후 session exit을 하게 되면 top block에서 반영이 되어 lef 형식으로 나타나게 된다. 물론 set_module_model -type flexilm으로 하면 내부 바뀐 point를 확인 할 수 있고, 기본적으로 session 종료 시 lef 형식으로 top에서 나타나게 된다.
따라서, top에서 block의 step 이 끝나 flexilm에 대한 info를 전달받아 set_module_model -cell <block_name> -type flexilm으로 하여 commit을 해주고 나서 place_opt_design 및 normal flow로 진행한다. -->