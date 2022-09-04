
# [LeetCode 234. 回文链表](https://leetcode.cn/problems/palindrome-linked-list/)

> 给你一个单链表的头节点 `head` ，请你判断该链表是否为回文链表。如果是，返回 `true` ；否则，返回 `false` 。

```swift


class Solution {
    func isPalindrome(_ head: ListNode?) -> Bool {
        if head == nil {
            return false
        }
        var fast: ListNode? = head
        var slow: ListNode? = head
        var pre: ListNode? = head
        var prePre: ListNode? = nil

        while fast != nil && fast!.next != nil {
            pre = slow
            slow = slow!.next
            fast = fast!.next!.next
            pre!.next = prePre
            prePre = pre
        }
        if fast != nil {
            slow = slow!.next
        }

        while slow != nil && pre != nil {
            if slow!.val != pre!.val {
                return false
            }
            slow = slow!.next
            pre = pre!.next
        }
        return true
    }
}
/*
* https://leetcode.cn/problems/palindrome-linked-list/solution/wo-de-kuai-man-zhi-zhen-du-cong-tou-kai-shi-gan-ju/
*/