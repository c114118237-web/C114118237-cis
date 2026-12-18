import pandas as pd
import numpy as np

RANDOM_SEED = 42  # 固定 seed，任何隨機步驟都要用它，確保可重現
np.random.seed(RANDOM_SEED)

df_raw = pd.read_csv("credit-dirty.csv")
raw_rows = len(df_raw)

# 1. 排除缺漏 ID 的資料列（識別欄位不可為空）
missing_id_mask = df_raw["ID"].isna()
n_missing_id = int(missing_id_mask.sum())
df = df_raw[~missing_id_mask].copy()

# 2. 排除重複 ID 的資料列（保留第一筆）
dup_mask = df.duplicated(subset=["ID"], keep="first")
n_dup = int(dup_mask.sum())
df = df[~dup_mask].copy()

# 3. 格式化 ID 為字串（移除浮點數小數點 .0）
df["ID"] = df["ID"].astype(int).astype(str)

# 4. 清理 AGE：'unknown' 與超出 [18, 100] 範圍的值（例如 -1）設為 NULL
age_num = pd.to_numeric(df["AGE"], errors="coerce")
age_invalid = (age_num < 18) | (age_num > 100)
df["AGE"] = age_num.where(~age_invalid, np.nan).astype("Int64")

# 5. 清理 MARITAL_STATUS：僅保留 single / married / divorced，其餘（如 '??'）設為 NULL
valid_marital = {"single", "married", "divorced"}
df["MARITAL_STATUS"] = df["MARITAL_STATUS"].where(
    df["MARITAL_STATUS"].isin(valid_marital), np.nan
)

# 6. 清理 PAY_0：'late' 無法判定逾期月數，設為 NULL；超出 [-2, 9] 的值亦設為 NULL
pay_num = pd.to_numeric(df["PAY_0"], errors="coerce")
pay_invalid = (pay_num < -2) | (pay_num > 9)
df["PAY_0"] = pay_num.where(~pay_invalid, np.nan).astype("Int64")

# 7. 清理 signup_at：統一轉換為 ISO-8601 UTC 格式，'not-a-date' 設為 NULL
def parse_signup(val):
    if pd.isna(val) or str(val).strip() == "not-a-date":
        return np.nan
    try:
        ts = pd.to_datetime(str(val).strip(), utc=True)
        return ts.strftime("%Y-%m-%dT%H:%M:%SZ")
    except Exception:
        return np.nan

df["signup_at"] = df["signup_at"].apply(parse_signup)

# 8. BILL_AMT1、default、LEAK_FUTURE_DEFAULT 依規定保留欄位
clean_rows = len(df)
print(f"處理前總列數：{raw_rows}")
print(f"排除缺漏 ID 列數：{n_missing_id}")
print(f"排除重複 ID 列數：{n_dup}")
print(f"處理後總列數：{clean_rows}")

total_cells = clean_rows * len(df.columns)
total_na = int(df.isna().sum().sum())
print(f"整體 missing_rate：{total_na}/{total_cells} = {total_na / total_cells:.2%}")
print("\n各欄空值數與比例：")
for col in df.columns:
    na_cnt = int(df[col].isna().sum())
    print(f"  {col}: {na_cnt} ({na_cnt / clean_rows:.2%})")

df.to_csv("credit-clean.csv", index=False)