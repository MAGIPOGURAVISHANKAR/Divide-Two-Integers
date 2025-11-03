# Divide-Two-Integers
class Solution:  def divide(self,a,b):   M,m=2**31-1,-2**31   if a==m and b==-1:return M   s=-1 if(a&lt;0)^(b&lt;0)else 1   a,b=abs(a),abs(b);r=0   while a>=b:    t,c=b,1    while a>=(t&lt;&lt;1):t&lt;&lt;=1;c&lt;&lt;=1    a-=t;r+=c   return max(m,min(M,s*r))
