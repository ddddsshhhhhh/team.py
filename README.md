# team.py
"""
Module: team.py
توضیحات: این ماژول حاوی کلاس Team است که ویژگی‌های فنی هر تیم و منطق اصلی شبیه‌سازی مسابقات 
و ضربات پنالتی را در خود جای داده است.
"""

import random
import numpy as np

class Team:
    """
    کلاسی برای نمایش یک تیم فوتبال و شبیه‌سازی عملکردهای آن.

    Attributes:
        name (str): نام تیم.
        attack (int): قدرت تهاجمی تیم (0-100).
        defense (int): قدرت دفاعی تیم (0-100).
        rank (int): رتبه فیفا.
        goals_for (int): گل‌های زده در مرحله گروهی.
        goals_against (int): گل‌های خورده در مرحله گروهی.
        points (int): امتیازات کسب شده در مرحله گروهی.
    """

    def __init__(self, name: str, attack: int, defense: int, rank: int):
        """مقداردهی اولیه ویژگی‌های تیم."""
        self.name = name
        self.attack = attack
        self.defense = defense
        self.rank = rank
        # متغیرهای آماری که در طول تورنمنت تغییر می‌کنند
        self.goals_for = 0
        self.goals_against = 0
        self.points = 0

    def __str__(self) -> str:
        """نمایش نام تیم در هنگام چاپ آبجکت."""
        return self.name

    def goal_difference(self) -> int:
        """محاسبه تفاضل گل (گل‌زده منهای گل‌خورده)."""
        return self.goals_for - self.goals_against

    def reset_stats(self):
        """صفر کردن آمار تیم برای شروع یک شبیه‌سازی جدید."""
        self.goals_for = 0
        self.goals_against = 0
        self.points = 0

    @staticmethod
    def p_generator(lambda_self_p: float, lambda_opponent_p: float) -> str:
        """
        شبیه‌سازی ضربات پنالتی با استفاده از احتمالات موفقیت.

        Args:
            lambda_self_p (float): احتمال گل شدن پنالتی تیم اول.
            lambda_opponent_p (float): احتمال گل شدن پنالتی حریف.
        
        Returns:
            str: شناسه برنده ("t_self" یا "t_opponent").
        """
        # محدود کردن احتمالات در بازه منطقی 0.05 تا 0.95
        lambda_self_p = max(0.05, min(0.95, lambda_self_p))
        lambda_opponent_p = max(0.05, min(0.95, lambda_opponent_p))

        # ساختار داده برای پیگیری وضعیت ضربات
        result = {
            "t_self": {"score": 0, "remaining": 5, "shot_taken": 0},
            "t_opponent": {"score": 0, "remaining": 5, "shot_taken": 0}
        }

        def shoot(probability: float) -> bool:
            """شبیه‌سازی یک ضربه با تولید عدد تصادفی."""
            return random.random() < probability

        # ۵ ضربه ابتدایی طبق قوانین فیفا
        for _ in range(5):
            # نوبت تیم اول
            result["t_self"]["shot_taken"] += 1
            if shoot(lambda_self_p):
                result["t_self"]["score"] += 1
            result["t_self"]["remaining"] -= 1

            # بررسی ریاضی برای پایان زودهنگام (اگر حریف نتواند جبران کند)
            if result["t_self"]["score"] > result["t_opponent"]["score"] + result["t_opponent"]["remaining"]:
                return "t_self"

            # نوبت تیم دوم
            result["t_opponent"]["shot_taken"] += 1
            if shoot(lambda_opponent_p):
                result["t_opponent"]["score"] += 1
            result["t_opponent"]["remaining"] -= 1

            if result["t_opponent"]["score"] > result["t_self"]["score"] + result["t_self"]["remaining"]:
                return "t_opponent"

        # مرگ ناگهانی (Sudden Death) در صورت تساوی بعد از ۵ ضربه
        while result["t_self"]["score"] == result["t_opponent"]["score"]:
            if shoot(lambda_self_p): result["t_self"]["score"] += 1
            if shoot(lambda_opponent_p): result["t_opponent"]["score"] += 1

        return "t_self" if result["t_self"]["score"] > result["t_opponent"]["score"] else "t_opponent"

    def simulate_match(self, opponent: 'Team', is_knockout: bool = False) -> dict:
        """
        شبیه‌سازی کامل یک مسابقه فوتبال بین دو تیم.

        Args:
            opponent (Team): شیء تیم حریف.
            is_knockout (bool): آیا بازی در مرحله حذفی است؟
        
        Returns:
            dict: شامل اسکور نهایی و شیء برنده.
        """
        # فرمول محاسبه نرخ گل (Expected Goals) بر اساس حمله خودی و دفاع حریف
        lambda_self = (self.attack / 100) * 1.5 + (1 - opponent.defense / 100) * 0.8
        lambda_opponent = (opponent.attack / 100) * 1.5 + (1 - self.defense / 100) * 0.8

        # شبیه‌سازی گل‌ها با توزیع پواسون (مناسب برای وقایع نادر در بازه زمانی)
        goals_self = int(np.random.poisson(lam=lambda_self))
        goals_opponent = int(np.random.poisson(lam=lambda_opponent))

        total_goals_self, total_goals_opponent = goals_self, goals_opponent
        winner = None

        # منطق وقت اضافه و پنالتی برای مراحل حذفی
        if is_knockout and total_goals_self == total_goals_opponent:
            # نرخ گل در وقت اضافه (۳۳ درصد زمان عادی)
            goals_self_extra = int(np.random.poisson(lam=0.33 * lambda_self))
            goals_opponent_extra = int(np.random.poisson(lam=0.33 * lambda_opponent))
            total_goals_self += goals_self_extra
            total_goals_opponent += goals_opponent_extra

            if total_goals_self == total_goals_opponent:
                # محاسبه احتمال موفقیت در پنالتی بر اساس اختلاف قدرت
                l_s_p = 0.75 + (self.attack - opponent.defense) / 250
                l_o_p = 0.75 + (opponent.attack - self.defense) / 250
                p_winner = self.p_generator(l_s_p, l_o_p)
                winner = self if p_winner == "t_self" else opponent

        # تعیین برنده در صورت عدم نیاز به پنالتی
        if winner is None:
            if total_goals_self > total_goals_opponent: winner = self
            elif total_goals_opponent > total_goals_self: winner = opponent

        # بروزرسانی امتیازات در مرحله گروهی
        if not is_knockout:
            self.goals_for += total_goals_self
            self.goals_against += total_goals_opponent
            opponent.goals_for += total_goals_opponent
            opponent.goals_against += total_goals_self
            if total_goals_self > total_goals_opponent: self.points += 3
            elif total_goals_opponent > total_goals_self: opponent.points += 3
            else:
                self.points += 1
                opponent.points += 1

        return {"score": (total_goals_self, total_goals_opponent), "winner": winner}
