
#include <stdio.h>
struct student{
    int rno;
    char name[20];
    float marks;
    
};
int main(){
    FILE *fp;
    struct student s,s2;
    printf("25331A05D6\n");
    printf("enter the rollno,name,marks\n");
    scanf("%d%s%f",&s.rno,s.name,&s.marks);
    fp=fopen("student.dat","wb");
    fwrite(&s,sizeof(s),1,fp);
     printf("%d %s %2.f\n",s.rno,s.name,s.marks);
    fclose(fp);
    
    fp=fopen("student.dat","rb");
    fread(&s2,sizeof(s2),1,fp);
    printf("%d %s %2.f",s.rno,s.name,s.marks);
    fclose(fp);
    return 0;
}
