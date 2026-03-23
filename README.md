# QA-DSA---51--count-lastwordOfSentance

/**
 * @param {string} s
 * @return {number}
 */
var lengthOfLastWord = function(s) {
    // s= s.trim()
    // s=s.split(" ")
    // return s[s.length-1].length

    // let n= s.length-1
    // while(n>=0){
    //     if(s[n]!==" "){
    //         break
    //     }
    //     --n
    // }

    // let count=0

    // while(n>=0){
    //     if(s[n]!==" "){
    //         --n
    //         count++
    //     }else{
    //         break
    //     }
    // }

    // return count

let n= s.length-1
let count=0
    while(n>=0){
        if(s[n]!==" "){
            ++count
        }else if(count >0){
            break
        }
        --n
    }
    return count
};
