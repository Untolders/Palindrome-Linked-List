You are given the head of a singly linked list of positive integers. You have to check if the given linked list is palindrome or not.

Examples:
```
Input:
   
Output: true
Explanation: The given linked list is 1 -> 2 -> 1 -> 1 -> 2 -> 1, which is a palindrome.
```
```
Input:
   
Output: false
Explanation: The given linked list is 10 -> 20 -> 30 -> 40 -> 50, which is not a palindrome.
```
Constraints:
1 ≤ number of nodes ≤ 105
0 ≤ node->data ≤ 103


```cpp
/*
class Node {
  public:
    int data;
    Node *next;

    Node(int x) {
       data = x;
       next = NULL;
    }
};
*/

class Solution {
  public:
    bool isPalindrome(Node *head) {
       Node* slow=head;
Node*  fast=head;
Node* temp=head;

int size=0;

while(temp){
    
    temp=temp->next;
    
    size++;
}

 

while(fast && fast->next){
    
    slow=slow->next;
    
    fast=fast->next->next;
}


Node* prev=nullptr;

Node* curr=slow;


while(curr){
    
   Node* next=curr->next;
    curr->next=prev;
    prev=curr;
    
    curr=next;
}


slow=prev;


while(slow){
    
    if(slow->data!=head->data){
        
       return false;
    }
    else{
     slow=slow->next;
        
        head=head->next;
        
    }
}

return true;
    }
};

```
