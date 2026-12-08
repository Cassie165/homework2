# homework2

    static void Main()
    {
        string input = Console.ReadLine();
        string[] usernames = input.Split(',');

        foreach (string username in usernames)
        {
            bool hasValidLength = username.Length >= 3 && username.Length <= 16;
            bool startsWithLetter = username.Length > 0 && char.IsLetter(username[0]);
            bool hasNoSpaces = !username.Contains(" ");

            if (hasValidLength && startsWithLetter && hasNoSpaces)
            {
                Console.WriteLine(username);
            }
        }
    }
