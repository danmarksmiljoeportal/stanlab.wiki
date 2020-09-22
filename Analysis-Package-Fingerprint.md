# .NET C#

```csharp
public static class PackageAnalysisFingerprintGenerator
{
    private static string _alphabet = "SYWBPQVHCDANRLTKGEXIMUZOJF0123456789";

    public static string Generate(IEnumerable<(int Parameter, int Fraction, int Unit)> analyses)
    {
        if (!analyses.Any())
            throw new Exception("Sequence contains no element");

        var fingerprint = "";

        var hashCode = GenerateAnalysisPackageHashCode(analyses);
        var hashedAlphabet = GenerateSaltedAlphabet(hashCode);

        foreach (var sequence in GenerateSequence(hashCode))
        {
            fingerprint += hashedAlphabet[(int)(sequence % hashedAlphabet.Length)];
        }

        return fingerprint;
    }

    /// <summary>
    /// Linear congruential generator
    /// </summary>
    /// <param name="seed"></param>
    /// <returns></returns>
    private static IEnumerable<long> GenerateSequence(long seed)
    {
        long m = 4294967295;
        long a = 1664525;
        long c = 1013904223;

        long start = seed;

        for (int i = 0; i < 6; i++)
        {
            start = (a * start + c) % m;
            yield return start;
        }
    }

    private static int GenerateAnalysisHashCode(int parameter, int fraction, int unit)
    {
        int result = parameter << 7;
        result ^= fraction >> 11;
        result ^= unit << 13;
        //result ^= analysis.Method >> 17;

        return result;
    }

    private static uint GenerateAnalysisPackageHashCode(IEnumerable<(int Parameter, int Fraction, int Unit)> analysisPackage)
    {
        var result = int.MaxValue;

        var distinctAnalysisPackageHashCode = analysisPackage
            .Select(x => GenerateAnalysisHashCode(x.Parameter, x.Fraction, x.Unit))
            .Distinct();

        foreach (var hashCode in distinctAnalysisPackageHashCode)
        {
            result ^= hashCode;
        }

        return (uint)Math.Abs(result);
    }

    private static string GenerateSaltedAlphabet(uint hashCode)
    {
        int n;

        var salt = GenerateSalt(hashCode);
        var letters = _alphabet.ToCharArray();

        for (int i = letters.Length - 1, v = 0, p = 0; i > 0; i--, v++)
        {
            v %= salt.Length;
            p += (n = salt[v]);
            var j = (n + v + p) % i;
            var temp = letters[j];
            letters[j] = letters[i];
            letters[i] = temp;
        }

        return new string(letters);

    }

    private static string GenerateSalt(uint hashCode)
    {
        var result = "";

        do
        {
            result += _alphabet[(int)(hashCode % _alphabet.Length)];
            hashCode = (uint)(hashCode / _alphabet.Length);
        }
        while (hashCode > 0);

        return result;
    }
}
```