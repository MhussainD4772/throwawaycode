package com.ptaf.utils;

import com.microsoft.playwright.*;

public class OutlookLoginCheck {
    public static void main(String[] args) {
        try (Playwright playwright = Playwright.create()) {
            BrowserContext edge = OutlookBrowser.open(playwright);
            Page page = edge.pages().get(0);

            page.navigate("https://vsargwebqa01.myfnb.us:5048/");
            System.out.println("Opened: " + page.title());

            page.waitForTimeout(15000);
            edge.close();
        }
    }
}
