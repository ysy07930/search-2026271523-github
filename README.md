{
  "nbformat": 4,
  "nbformat_minor": 0,
  "metadata": {
    "colab": {
      "provenance": [],
      "authorship_tag": "ABX9TyOuqXqhiY1zjjxEwysX/ePt",
      "include_colab_link": true
    },
    "kernelspec": {
      "name": "python3",
      "display_name": "Python 3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "cells": [
    {
      "cell_type": "markdown",
      "metadata": {
        "id": "view-in-github",
        "colab_type": "text"
      },
      "source": [
        "<a href=\"https://colab.research.google.com/github/ysy07930/-/blob/main/search_before(%EA%B5%AC%EC%A1%B0_%EA%B0%9C%EC%84%A0_%EC%A0%84).ipynb\" target=\"_parent\"><img src=\"https://colab.research.google.com/assets/colab-badge.svg\" alt=\"Open In Colab\"/></a>"
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "from pathlib import Path\n",
        "\n",
        "folder = Path(\"예시텍스트폴더\")\n",
        "folder.mkdir(parents=True, exist_ok=True)\n",
        "\n",
        "samples = {\n",
        "    \"a.txt\": \"오늘은 코랩에서 파이썬 기초를 연습했다.\",\n",
        "    \"b.txt\": \"파이썬 공부 재미있다! 파이썬 정렬도 해보고 파이썬 검색도 만든다.\",\n",
        "    \"c.txt\": \"오늘은 날씨가 맑고 산책하기 좋은 하루였다.\",\n",
        "}\n",
        "\n",
        "for filename, text in samples.items():\n",
        "    (folder / filename).write_text(text, encoding=\"utf-8\")\n",
        "\n",
        "print(\"샘플 파일 생성 완료: 예시텍스트폴더\")"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "KNs2AjFDjYqq",
        "outputId": "a4475033-1de4-45b1-bd14-bac7ed0ab1c4"
      },
      "execution_count": null,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "샘플 파일 생성 완료: 예시텍스트폴더\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "%%writefile search_before.py\n",
        "import csv\n",
        "from datetime import datetime\n",
        "from pathlib import Path\n",
        "\n",
        "\n",
        "def search_files(keyword: str, folder: Path = Path(\"예시텍스트폴더\")) -> list[dict]:\n",
        "    keyword = keyword.strip()\n",
        "    if not keyword:\n",
        "        raise ValueError(\"검색 키워드는 공백일 수 없습니다.\")\n",
        "\n",
        "    if not folder.is_dir():\n",
        "        raise FileNotFoundError(f\"검색 폴더를 찾을 수 없습니다: {folder}\")\n",
        "\n",
        "    results: list[dict] = []\n",
        "    for txt_path in folder.glob(\"*.txt\"):\n",
        "        try:\n",
        "            content = txt_path.read_text(encoding=\"utf-8\")\n",
        "        except (UnicodeDecodeError, OSError) as exc:\n",
        "            print(f\"[파일 안내] '{txt_path}' 파일을 읽을 수 없어 건너뜁니다. ({exc})\")\n",
        "            continue\n",
        "\n",
        "        count = content.count(keyword)\n",
        "        if count > 0:\n",
        "            results.append({\n",
        "                \"filename\": txt_path.name,\n",
        "                \"path\": str(txt_path),\n",
        "                \"count\": count,\n",
        "            })\n",
        "\n",
        "    # 기본판: 파일명순 고정 정렬 (개선판에서 Strategy로 교체할 지점)\n",
        "    results.sort(key=lambda item: item[\"filename\"])\n",
        "    return results\n",
        "\n",
        "\n",
        "def append_search_history(\n",
        "    keyword: str,\n",
        "    result_count: int,\n",
        "    history_path: Path = Path(\"search_history.csv\"),\n",
        ") -> None:\n",
        "    is_new_file = not history_path.exists()\n",
        "    with history_path.open(\"a\", newline=\"\", encoding=\"utf-8\") as f:\n",
        "        writer = csv.writer(f)\n",
        "        if is_new_file:\n",
        "            writer.writerow([\"timestamp\", \"keyword\", \"result_count\"])\n",
        "        writer.writerow([\n",
        "            datetime.now().isoformat(timespec=\"seconds\"),\n",
        "            keyword,\n",
        "            result_count,\n",
        "        ])\n",
        "\n",
        "\n",
        "if __name__ == \"__main__\":\n",
        "    raw_keyword = input(\"검색할 키워드를 입력하세요: \")\n",
        "    try:\n",
        "        found = search_files(raw_keyword)\n",
        "    except (ValueError, FileNotFoundError) as exc:\n",
        "        print(f\"[오류 안내] {exc}\")\n",
        "    else:\n",
        "        cleaned_keyword = raw_keyword.strip()\n",
        "        append_search_history(cleaned_keyword, len(found))\n",
        "        print(f\"검색어 '{cleaned_keyword}' 결과 ({len(found)}건):\")\n",
        "        if not found:\n",
        "            print(\"일치하는 문서가 없습니다. (0건)\")\n",
        "        else:\n",
        "            for item in found:\n",
        "                print(f\"- {item['filename']} (등장 횟수: {item['count']}회) | 경로: {item['path']}\")"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "S0LktCHEl0WR",
        "outputId": "5855881b-fcbf-421c-d5c1-f565fc3c046f"
      },
      "execution_count": null,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "Writing search_before.py\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "!python search_before.py"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "UquNnQW2jb3J",
        "outputId": "6b90a284-97b1-4e95-bb8a-7977ff3b0ec0"
      },
      "execution_count": null,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "검색할 키워드를 입력하세요: \n",
            "[오류 안내] 검색 키워드는 공백일 수 없습니다.\n"
          ]
        }
      ]
    },
    {
      "cell_type": "code",
      "source": [
        "import csv\n",
        "from pathlib import Path\n",
        "\n",
        "\n",
        "def view_search_history(history_path: Path = Path(\"search_history.csv\")) -> None:\n",
        "    if not history_path.exists():\n",
        "        print(\"[기록 안내] 아직 search_history.csv 파일이 없습니다.\")\n",
        "        return\n",
        "\n",
        "    with history_path.open(\"r\", newline=\"\", encoding=\"utf-8\") as f:\n",
        "        rows = list(csv.reader(f))\n",
        "\n",
        "    if len(rows) <= 1:\n",
        "        print(\"[기록 안내] 저장된 검색 이력이 없습니다.\")\n",
        "        return\n",
        "\n",
        "    print(\"=== 검색 이력 (search_history.csv) ===\")\n",
        "    for row in rows[1:]:\n",
        "        timestamp, keyword, result_count = row\n",
        "        print(f\"- [{timestamp}] 검색어: '{keyword}' | 결과 수: {result_count}건\")\n",
        "\n",
        "\n",
        "view_search_history()"
      ],
      "metadata": {
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "id": "-7Sb20NDMoJF",
        "outputId": "53c11afe-9883-4670-f577-ed268a46ff46"
      },
      "execution_count": null,
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "=== 검색 이력 (search_history.csv) ===\n",
            "- [2026-11-30T01:44:25] 검색어: '파이썬' | 결과 수: 2건\n",
            "- [2026-11-30T01:46:11] 검색어: '파이썬' | 결과 수: 2건\n",
            "- [2026-11-30T02:02:43] 검색어: '파이썬' | 결과 수: 2건\n",
            "- [2026-11-30T02:03:38] 검색어: '파이썬' | 결과 수: 2건\n",
            "- [2026-11-30T02:04:11] 검색어: '파이썬' | 결과 수: 2건\n",
            "- [2026-11-30T02:08:17] 검색어: '데이터베이스' | 결과 수: 0건\n"
          ]
        }
      ]
    }
  ]
}
