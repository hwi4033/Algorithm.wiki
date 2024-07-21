두 개의 포인터를 두고 값들을 비교하여 문제를 해결하는 알고리즘이다.  
start와 end(left와 right) : 참조 변수 생성


```
int[] ary = new int[] { 1, 2, 5, 2, 5 };

int m = 5;
int sum = 0;        // 부분합을 저장할 변수

int count = 0;
int start = 0;
int end = 0;

while (start <= end)
{
    if (sum >= m)
    {
        sum -= ary[start++];
    }
    else if (end >= ary.Length)
    {
        break;
    }
    else
    {
        sum += ary[end++];
    }

    if (sum == m)
    {
        count++;
    }
}

Console.WriteLine(count);
```

# 수행 과정
1. 시작점과 끝점이 첫 번째 원소의 인덱스를 가리키게 한다.
2. 현재 부분합이 M과 같다면 카운트한다.
3. 현재 부분합이 M보다 작다면 end를 1 증가시킨다.
4. 현재 부분합이 M보다 크거나 같다면 start를 1 증가시킨다.

![투 포인터 초기 상태](https://github.com/user-attachments/assets/642604c5-5c4d-4c6a-bad3-03864cba5ab6)


부분합이 M보다 작으므로 end를 1 증가  


![투 포인터 01](https://github.com/user-attachments/assets/1c03a9fb-ce4e-430b-9d6d-7ead05606459)


부분합이 M보다 작으므로 end를 1 증가  


![투 포인터 02](https://github.com/user-attachments/assets/3758631b-6168-4fd3-a996-4da8bb25af89)


부분합이 M보다 작으므로 end를 1 증가  


![투 포인터 03](https://github.com/user-attachments/assets/b730e1c4-7411-44b8-84c7-735de8398370)


부분합이 M보다 크므로 start를 1 증가


![투 포인터 04](https://github.com/user-attachments/assets/d2a7963c-7558-4882-a1f0-1ca7e1f9251b)


부분합이 M보다 크므로 start를 1 증가  


![투 포인터 05](https://github.com/user-attachments/assets/9bb13e7d-bdcd-43c7-8e76-02308ea42ea3)


부분합이 M이랑 같으므로 count를 1 증가한 후 start를 1 증가 


![투 포인터 06](https://github.com/user-attachments/assets/f53c55fa-4ae2-4158-9bd3-8fc5f4c40ffb)


부분합이 M보다 작으므로 end를 1 증가  


![투 포인터 07](https://github.com/user-attachments/assets/84134079-d3d3-4213-b34b-591cdf2d9bed)


부분합이 M보다 작으므로 end를 1 증가  


![투 포인터 08](https://github.com/user-attachments/assets/b915e3a8-582e-4aab-9eec-608022beca1e)


부분합이 M보다 크므로 start를 1 증가  


![투 포인터 09](https://github.com/user-attachments/assets/3ee7b04f-f595-4ad4-a091-b829d18c3531)


부분합이 M이랑 같으므로 count를 1 증가


![투 포인터 10](https://github.com/user-attachments/assets/06402133-fc08-4fd9-90f5-dc9c67c5073d)


부분합이 M이랑 같거나 크므로 start를 1 증가


![투 포인터 11](https://github.com/user-attachments/assets/37632bd1-9bb5-445d-b4d9-e0cdb025ae5d)


이후 부분합이 M보다 작아 end를 1 증가시키면 조건문을 통해 while문을 벗어나게 된다.  