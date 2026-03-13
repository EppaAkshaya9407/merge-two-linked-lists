class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
class Solution:
    def mergeTwoLists(self, list1, list2):
        l = ListNode()
        t = l
        while list1 and list2:
            if list1.val < list2.val:
                t.next = list1
                list1 = list1.next
            else:
                t.next = list2
                list2 = list2.next
            t = t.next
        if list1:
            t.next = list1
        elif list2:
            t.next = list2

        return l.next
arr1 = list(map(int, input("Enter sorted elements of list1: ").split()))
arr2 = list(map(int, input("Enter sorted elements of list2: ").split()))
head1 = ListNode(arr1[0])
temp = head1
for i in range(1, len(arr1)):
    temp.next = ListNode(arr1[i])
    temp = temp.next
head2 = ListNode(arr2[0])
temp = head2
for i in range(1, len(arr2)):
    temp.next = ListNode(arr2[i])
    temp = temp.next
obj = Solution()
result = obj.mergeTwoLists(head1, head2)
print("Merged List:")
temp = result
while temp:
    print(temp.val, end=" -> ")
    temp = temp.next
print("None")
