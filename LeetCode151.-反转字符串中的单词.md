```javascript
// 剑指 Offer 58 - I. 翻转单词顺序：https://leetcode.cn/problems/fan-zhuan-dan-ci-shun-xu-lcof/description/?envType=study-plan-v2&id=coding-interviews
// 同151. 反转字符串中的单词：https://leetcode.cn/problems/fan-zhuan-dan-ci-shun-xu-lcof/description/
    var reverseWords = function(s) {
        const space = ' ';
        const length = s.length;
        let right = length - 1;
        let left = 0;
        let result = '';
    
        while (right >= 0) {
            while (right >= 0 && s[right] === space) {
                right -= 1;
            }
            if (right < 0) {
                break;
            }
    
            for (left = right; left >= 0 && s[left] !== space; left -= 1);
            // 注意substring的第二个参数指的是结束的索引
            const subRes = s.substring(left+1, right + 1)
            console.log('subRes', subRes);
            result = result + subRes + space;
            right = left;
        }
        return result.substring(0, result.length - 1)
    };

    const words = 'the sky is blue';
    const result = reverseWords(words)
    console.log('result', result);
    // 参考学习网址
    // https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/substring
    // https://zhuanlan.zhihu.com/p/476177150
```