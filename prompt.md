I am building a restaurant order management ai system using langgraph i will explain you very clearly what i want and what is architecture . I will also explain you nodes the stata and the edges. In the end i will give you test cases to simulate whether they pass or not.

The rough plan is as follows:-

There will be a user, when the code runs  user will give an order. this will be taken as an input which i will type This order should go to the llm. The order as of now should contain dish and required quantity.
for simplicity purpose for we will now limit the order to one particular dish and whatever quantity the user wants.
the llm will have to extract the order name and the  quantity  from the user input.
if the user input is irrelevant to food ordering, the llm should not process that and tell the user the same thing that it is an ai agent of food ordering and not a general purpose llm.

Once the llm has order dish and quantity
it will send that to a node Called order_confirm
The task of this order_confirm is to look at the menu (I will tell you the menu later in this prompt).
Then this node will decide one of 3 cases 
The order is partially availabe means quantity is not sufficient
the  order is not available at all (dish being not in the menu or 0 quantity available ).
it will put in this status of the state (I will telll you the exact content of ghe langgraph state as well )

Once the llm receives this 
if the status is confirmed(full available) it should call another node called cook.
if the status is partial or not available it should again prompt the user to decide the user can either place a new order or can confirm if he wants to go ahead with partial order

This order retrieve will be limited to three attempt meaning if after 3 attempt the user is not satisfied the sysytem will come to the END node

Now when the cookk node is called
there can be 2 case
either the cook is done then the status will be ready
and if the cooks fail (we can use a probability function ).  give 40% chances of fail and 60% chances of success

If the cook fails there should be 1 more attempt allowed for the cook to succeedd. if the cook fails even after these then the llm should issue a apology to the user and come to END state 

if the cook succeds, the status will be READY,
and the next node will be callwed which is serve 
similarly to cook this also has 2 cases
 serve pass and serve fail
 this also has 2 retry attempt 
 if the serves fails 2 times than  the llm should issue a apology to the user and come to END state 


if the serve succed the status should become complete and the llm should issure a message to the user saying your order is complete 
if the serve fails than the cook should be called one more time to retry.
Note that if cook has exhausted its retry attempt than it should not cook again and the llm should issue a apology and come to END state 

Now the state of langgraph

there should be annotated message betweent the llm and the user 

there should be order details 
dish name as str 
required quantity as int 
available quantity as sttr
order_confirm will write the available  quantity by reading the menu
the llm should get to know the order confirm status by reading state
if a dish is not available in the menu then orderconfirm should write 0 to avail quantity

then there should be status 
each node will update the status as specified in the above rules 
then order retry attempts which are 3
cook retry attempt which are 2
serve retry attempt which are 2
each time a failure happens and a node is retrying it should decrement the counter 
if any retriving counter becomes 0  it means it is over. llm should understand whether it has to give a retry or issue a apology by reading this  counter
in the end there should be final result wheter the order was completed or not

This is the menu 
burger 10
pizza 20 
momos 4
Write the code and ak if there any open questions from your side then ask 
I will give you some test scenarios to test later on



TC1 
a user asks unrelated question 
then he places a order whic is partial 
then he rejects the partial and wants to order again again he orders a dish which is not available expected. END due to order retry 

TC2
user places a order which can be available 
cook makes it fails once
cooks again success
serve fails once 
cooks retrieve success
serve does success
overall success


TC3 
user orders partal
 doesn not want partial
  orders again fuylly available 
  cooks kakes it fails 
  makes again success
   serve fails 
   cook retries success 
   serve fails again 
   cook does not retry ue to cook retru exhaist
    overall FAIl