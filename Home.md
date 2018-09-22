Welcome to the job_leetcode wiki!
1、sum 
c:
int* twoSum(int* nums, int numsSize, int target) {
   
    int *p=(int *)malloc(2*sizeof(int));
    for(int i=0;i<numsSize;i++)
    {
        for(int j=i+1;j<numsSize;j++)
        {
            if(nums[i]+nums[j]==target)
            {
                
                p[0]=i;
                p[1]=j;
                return p;
            }
        }
        
    }
   
    return p;
}

2、c++
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
       

    map<int,int> m;
    vector<int>ans;
   
    for(int i=0;i<nums.size();i++)
    {
        m[nums[i]]=i;
        
    }
    for(int i=0;i<nums.size();i++)
    {
        int complement=target-nums[i];
        if(m.find(complement)!=m.end()&&m[complement]!=i)
        {
            if(m[complement]>i)
            {
                ans.push_back(i);
                ans.push_back(m[complement]);
                return ans;
            }
            else{
           ans.push_back(m[complement]);
            ans.push_back(i);
            return ans;
             }
        }
        
    }
   return ans;
}

 
};

3、c++
