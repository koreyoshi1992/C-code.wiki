Welcome to the C-code wiki!
`class String
{
	public:
		String(const char *str=NULL);//普通的默认构造函数
		String(const String &other);//拷贝构造函数
		~String(void);//析构函数
		String & operator =(const String &ohter);
	private:
		char *m_String;
};

String ::~String(void)//析构函数的实现
{
	cout<<"Destructing"<<endl;
	if(m_String==NULL)
	{
		delete [] m_String;
		m_String =NULL;
	}

}

String::String(const char*str)//普通构造函数
{
	cout<<"Constructing"<<endl;
	if(str==NULL)
	{
		m_String = new char[1];
		*m_String ='\0';
	}
	else
	{
		m_String = new char[strlen(str)+1];//为数据成员分配字符串空间
		strcpy(m_String,str);
	}
}

String::String(const String &other)
{
	cout<<"Constructing Copy"<<endl;
	m_String = new char[strlen(other.m_String)+1];
	strcpy(m_String,other.m_String);
}

String & String::operator=(const String &other)
{
	cout<<"Operate = Function"<<endl;
	if(this==&other)
	{
		return *this;
	}
	delete [] m_String;
	m_String = new char(strlen(other.m_String)+1);
	strcpy(m_String,other.m_String);
	return *this;
}

int main()
{
	String a("Hello");
	String b("world");
	String c(a);
	c=b;
	return 0;
}`