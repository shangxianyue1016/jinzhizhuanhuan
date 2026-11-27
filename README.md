# jinzhizhuanhuan
一个可以进制转换的程序
def base_convert(dec_num: int, base: int) -> str:
    if dec_num == 0:
        return "0"
    table = "0123456789ABCDEF"
    result = ""
    while dec_num > 0:
        result = table[dec_num % base] + result
        dec_num = dec_num // base
    return result


if __name__ == "__main__":
    num = int(input("输入一个十进制整数："))
    print("二进制：", base_convert(num, 2))
    print("八进制：", base_convert(num, 8))
    print("十六进制：", base_convert(num, 16))
